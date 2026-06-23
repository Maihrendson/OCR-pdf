# OCR-PDF — Pipeline local de extração de texto

**Data:** 2026-06-23
**Status:** Aprovado para planejamento

## Contexto e objetivo

Extrair texto **fiel e rastreável** de PDFs da Polícia Militar. Os documentos são
**sigilosos**, portanto **nenhum byte pode sair da rede interna** — proibido enviar
documentos a APIs/nuvem externas (ex.: Google Vision). Modelos de ML rodando 100%
offline são permitidos (o Tesseract se enquadra).

O escopo inicial é **somente extração de texto puro** — não há extração de campos
estruturados (nome, CPF, datas etc.) nesta fase. A saída é texto por página com
metadados de confiança, para permitir busca/indexação posterior e revisão humana
dos trechos incertos.

## Restrições e premissas

- **Egress zero**: todo processamento local; nenhuma chamada externa.
- **Volume**: médio recorrente (centenas a milhares de PDFs/mês). Lote, não tempo real.
- **Idioma**: português (`por`).
- **Linguagem**: Python.
- **Saída**: arquivos JSON em disco, em armazenamento interno criptografado.
- **Sem documentos reais sigilosos em testes** — usar PDFs sintéticos.

## Decisão de arquitetura

**Abordagem A — Tesseract direto, detecção por página.**

Descartada a abordagem centrada em OCRmyPDF: o forte do OCRmyPDF é gerar PDF
pesquisável (que não é o output desejado), e a camada de texto de um PDF **não
carrega o nível de confiança por palavra** — justamente o dado que precisamos para
rastreabilidade e revisão humana. Chamar o Tesseract diretamente (saída TSV) expõe
a confiança por palavra de forma limpa.

Podemos reutilizar as ferramentas de pré-processamento que o OCRmyPDF usa por baixo
(deskew/limpeza via leptonica/unpaper) sem depender do fluxo de PDF pesquisável dele.

## Pipeline (por página)

```
PDF de entrada
  └─ para cada PÁGINA:
       1. A página tem texto extraível com densidade plausível? (heurística)
            ├─ SIM → extrai com PyMuPDF        → fonte="nativa", confiança=null (exato)
            └─ NÃO → rasteriza a página (~300 DPI)
                     → pré-processa (deskew + denoise; configurável)
                     → Tesseract (lang=por, saída TSV)
                     → fonte="ocr", confiança real por palavra
  └─ monta JSON do documento
  └─ apaga com segurança os arquivos temporários (try/finally)
  └─ grava JSON + registro de auditoria
```

**Detecção é por página, não por documento** — protege do caso comum de PDF digital
com uma página de assinatura escaneada (ou vice-versa). Errar isso é silencioso:
páginas saem vazias ou com lixo sem alerta.

## Heurística de detecção (nativa vs escaneada)

Não basta "a página tem algum texto?" — um scan ruim pode ter camada de texto-lixo
de um OCR anterior. Regra:

- A página é **nativa** se o texto extraível tiver **densidade plausível** — ex.:
  ≥ ~100 caracteres "reais" e/ou caracteres por unidade de área acima de um limiar.
- Abaixo do limiar → tratada como **escaneada** e enviada ao OCR.
- Os limiares são **configuráveis**, pois dependem do material real.

## Confiança — exposta sem enganar

A média de confiança da página esconde uma única palavra crítica corrompida. Por isso
cada página registra:

- `confianca_media`
- `confianca_minima`
- `palavras_abaixo_do_limiar` (quantidade)
- `precisa_revisao` (booleano que dispara a revisão humana quando a página fica abaixo
  do critério configurado)

Páginas nativas têm `fonte="nativa"` e `confianca=null` (extração exata, sem OCR).

## Schema de saída (JSON por documento)

```json
{
  "arquivo": "boletim_123.pdf",
  "hash_sha256": "…",
  "processado_em": "2026-06-23T12:00:00Z",
  "paginas": [
    {
      "numero": 1,
      "fonte": "nativa",
      "texto": "…",
      "confianca_media": null,
      "confianca_minima": null,
      "palavras_abaixo_do_limiar": 0,
      "precisa_revisao": false
    },
    {
      "numero": 2,
      "fonte": "ocr",
      "texto": "…",
      "confianca_media": 96.4,
      "confianca_minima": 71,
      "palavras_abaixo_do_limiar": 2,
      "precisa_revisao": false
    }
  ]
}
```

## Segurança (dado sigiloso — não-negociável)

- **Temporários seguros**: imagens rasterizadas vão para diretório temporário
  restrito e são **apagadas de forma garantida** mesmo em erro/crash (`try/finally`).
- **Sem conteúdo em log**: logs registram apenas metadados (nome do arquivo, página,
  status, confiança) — nunca o texto extraído.
- **Trilha de auditoria**: quem/o quê/quando processou cada arquivo, com o
  hash SHA-256 do original.
- **Armazenamento interno criptografado** para JSON de saída e PDFs originais
  (mecanismo definido conforme o ambiente de produção).

## Operação (lote recorrente, idempotente)

- Comando que recebe uma pasta ou lista de PDFs.
- Processa em paralelo (`--jobs` ≈ nº de núcleos).
- **Idempotente**: reprocessar não duplica — pula arquivos já processados pelo hash.
- Uma máquina resolve o volume; sem fila distribuída.

## Componentes (unidades isoladas)

1. **`detector`** — dada uma página, decide nativa vs escaneada (heurística de densidade).
2. **`extrator_nativo`** — extrai texto de página nativa via PyMuPDF.
3. **`ocr`** — rasteriza, pré-processa e roda Tesseract (TSV), devolvendo texto + confiança.
4. **`preprocessador`** — deskew/denoise configurável da imagem da página.
5. **`montador_json`** — agrega páginas no schema de saída + métricas de confiança.
6. **`tempfile_seguro`** — contexto que garante criação e remoção segura de temporários.
7. **`auditoria`** — registra trilha (hash, timestamp, ator, status).
8. **`runner`** — orquestra o lote, paralelismo e idempotência por hash.

Cada unidade tem propósito único, interface clara e é testável isoladamente.

## Estratégia de testes

PDFs **sintéticos** cobrindo:

- nativo puro;
- escaneado puro;
- **misto** (páginas nativas + escaneada);
- escaneado de baixa qualidade (confirmar que `precisa_revisao` dispara);
- garantia de remoção de temporários após erro simulado.

Nenhum documento sigiloso real nos testes.

## Fora de escopo (YAGNI nesta fase)

- Extração de campos estruturados (NER, regex de campos).
- Geração de PDF pesquisável.
- Índice/busca full-text (banco de busca).
- Fila distribuída / GPU.
- Carga em PostgreSQL (pode ser adicionada depois sobre os JSON gerados).
