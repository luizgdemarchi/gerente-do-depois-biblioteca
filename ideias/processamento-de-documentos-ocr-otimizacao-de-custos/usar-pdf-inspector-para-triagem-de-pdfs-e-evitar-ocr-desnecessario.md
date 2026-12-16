---
id: "7c22198e-6777-4b5c-83d8-5947a532f48a"
titulo: "Usar pdf-inspector para triagem de PDFs e evitar OCR desnecessário"
categoria: "Processamento de documentos / OCR / Otimização de custos"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["pdf-inspector", "FireCrawl", "OCR", "classificação de PDF", "extração de texto", "Markdown", "Rust", "Python", "Node.js"]
versao: 1
atualizado_em: "2026-11-13T13:05:59.904514+00:00"
repositorio: "https://github.com/firecrawl/pdf-inspector"
---

# Usar pdf-inspector para triagem de PDFs e evitar OCR desnecessário

Reduzir custos e latência de processamento de PDFs classificando primeiro se são baseados em texto ou escaneados, extraindo texto localmente dos PDFs de texto e enviando apenas os escaneados para OCR.

## Como aplicar

1. Instalar pdf-inspector via pip, npm ou cargo
2. Classificar cada PDF para determinar se é texto, escaneado, imagem ou misto
3. Extrair texto e converter para Markdown das páginas baseadas em texto
4. Enviar apenas páginas escaneadas para OCR
5. Integrar no pipeline de processamento de documentos

## Quando usar

- Sistemas que processam grandes volumes de PDFs (notas fiscais, contratos, documentos)
- Quando há custos significativos com APIs de OCR
- Quando se deseja processamento local rápido sem depender de nuvem

## Cuidados

- PDFs escaneados ainda requerem OCR
- Requer ambiente com suporte a Rust/Python/Node.js
- Benchmarks realizados pela própria FireCrawl, validar com próprios dados

## Repositório

[firecrawl/pdf-inspector](https://github.com/firecrawl/pdf-inspector) · 20015 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

Fast Rust library for PDF inspection, classification, and text extraction. Intelligently detects scanned vs text-based PDFs to enable smart routing decisions.

O pdf-inspector é uma biblioteca Rust rápida para classificação e extração de texto de PDFs. Ele detecta automaticamente se um PDF é baseado em texto, escaneado, baseado em imagem ou misto, com pontuação de confiança e roteamento por página para OCR. Extrai texto com consciência de posição, informações de fonte, coordenadas e ordem de leitura em múltiplas colunas, convertendo para Markdown limpo com cabeçalhos, listas, blocos de código, tabelas e formatação. Suporta OCR seletivo, processando apenas páginas necessárias localmente com PP-OCRv6 Small, e funciona em Python, Node.js, navegador (WebAssembly), Rust e CLI. O design evita carregamento redundante e mantém builds leves por padrão.

### Como usar

1. Instale o pacote para a linguagem desejada (Python via pip, Node.js via npm, Rust via cargo, ou CLI via cargo install).
2. Carregue o arquivo PDF em memória ou forneça o caminho do arquivo.
3. Chame a função de processamento principal (ex.: process_pdf) para obter classificação e Markdown.
4. Se necessário, use a função com OCR seletivo (ex.: process_pdf_with_ocr) para enviar apenas páginas escaneadas ao OCR local.
5. Utilize o resultado: tipo do PDF, texto em Markdown, coordenadas e metadados para posterior processamento.

### Requisitos

- Ambiente de execução compatível: Python 3.8+, Node.js 16+, Rust 1.70+, ou navegador com suporte a WebAssembly.
- Instalação do pacote pdf-inspector correspondente (PyPI, npm, crates.io).
- Para OCR seletivo: dependências externas opcionais como PDFium, ONNX Runtime e arquivos de modelo PP-OCRv6 Small.
- Arquivos PDF para processamento.

### Vale a pena?

O projeto é altamente útil para pipelines que processam grandes volumes de PDFs, pois reduz custos e latência ao evitar OCR desnecessário em PDFs baseados em texto (cerca de 54% segundo os autores). A classificação rápida (10-50ms) e extração de alta qualidade tornam-no ideal para triagem inicial. Vale a pena guardar para qualquer sistema que precise de extração estruturada de PDFs localmente, com suporte a múltiplas linguagens e execução no navegador.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:00–0:05
  > A conta do OCR do seu cliente sobe a cada PDF, e mais da metade já tem o texto pronto.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:05–0:07
  > Dá pra parar de pagar por esses.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:07–0:12
  > Esse é o PDF Inspector, biblioteca in Rust da FireCrawl, feita para tratar PDF de texto
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:12–0:18
  > na própria máquina em menos de 200 milissegundos e pular o OCR pago no cerca de 54% que não
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:18–0:19
  > precisam.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:19–0:24
  > Ela descobre se o PDF é texto ou escaneado em 10 a 50 milissegundos, aponta as páginas
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:24–0:27
  > que precisam de OCR e converte o resto em Markdown.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:27–0:32
  > No teste da própria FireCrawl com 200 PDFs, ferramentas locais sem modelo e OCR desligado
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:32–0:36
  > teve a maior nota geral e leu tudo em 0,47 segundos.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:36–0:38
  > Duas concorrentes passaram de 16.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:38–0:43
  > Instala pelo PIP, NPM ou cargo, licença MT, com mais de 20 mil estrelas.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:43–0:47
  > Se a sua SoftwareHouse entrega a sistema que lê nota fiscal e contrato, você embute
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:47–0:50
  > isso no produto, e o cliente só paga o OCR pelo que é escaneado.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Fala · 0:50–0:52
  > Comenta a triagem que eu te mando o link.
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Texto na imagem · 0:15
  > a vasm chore(release): bump package versi. 2 months ago

View all files.

README MIT license Security

pdf-inspector
crtesio JUEZS3) [np [NN2ST) [pyelVALZS3] ficense im)

Fast Rust library for PDF classification and text extraction. By default it detects.
whether a PDF is text-based or scanned, extracts text with position awareness, and
converts to clean Markdown without OCR. Native Rust and CLI consumers can opt
into selective OCR. Includes bindings for Python, Node.js, and browser
WebAssemby

Built by Firecrawl to handle text-based PDFs locally in under 200ms, skipping
expensive OCR services…
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Texto na imagem · 0:30
  > without model-based PDF parsing are shown; OCR was disabled. Scores are 0-1,
higher is better.

Reading di Speed
, Tables | Headings
Engine Overail | Order | rs) | (MHS) (200

(NID) docs)
pdtinspector 0.875 0.915 0.814 0.788 0.4705
liteparse 0873 0913 0693 081 0.750s
opendataloader 0.831 0902 0489 0.739 2.569,
pymupdfálm 0735 0886 0401 0424 174175
markitdown 0.589 0844 0273 0000 16.165s,

Results were refreshed on July 31, 2026, on an Apple Ma Pro. Engine versions were
pdf-inspector 0.2.6, LiteParse 2.10:1, OpenDataLoader 2.2.1, PyMUPDFALLM 0.2.0,
and MarkitDown 0.1.5. Speed is the median of f…
- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Legenda da publicação
  > Comenta TRIAGEM que eu te mando a biblioteca que separa o PDF que já tem texto do PDF escaneado, para o seu sistema parar de pagar OCR à toa.

Em vez de mandar todo PDF para o OCR, o sistema classifica primeiro. O que já é texto ele extrai na própria máquina. Só o escaneado segue para o OCR.

→ pdf-inspector (firecrawl/pdf-inspector), mais de 20 mil estrelas no GitHub
→ Licença: MIT
→ Instalação: pip install pdf-inspector, npm install @firecrawl/pdf-inspector ou cargo add pdf-inspector
→ Segundo a Firecrawl: trata PDF de texto localmente em menos de 200 ms e pula o OCR nos cerca de 54% de PDFs…
