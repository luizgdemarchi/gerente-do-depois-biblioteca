---
id: "73e98aeb-48e1-4842-9d07-1d112c052e72"
titulo: "Uso da biblioteca efirecrawl/pdf-inspector-wasm para inspeção e OCR seletivo de PDFs no navegador via WebAssembly"
categoria: "Processamento de PDF / WebAssembly"
prioridade: "media"
tipo: "ideia"
etiquetas: ["pdf", "wasm", "ocr", "frontend", "efirecrawl"]
versao: 1
atualizado_em: "2026-11-13T13:06:54.826309+00:00"
---

# Uso da biblioteca efirecrawl/pdf-inspector-wasm para inspeção e OCR seletivo de PDFs no navegador via WebAssembly

Permitir detectar tipo de PDF (texto, escaneado, imagem), extrair markdown e aplicar OCR apenas nas páginas necessárias, rodando totalmente no navegador sem backend.

## Como aplicar

1. Instalar pacote via npm: npm install efirecrawl/pdf-inspector-wasm
2. Importar init e processPdf: import { init, processPdf } from 'efirecrawl/pdf-inspector-wasm'
3. Chamar await init() para inicializar WASM
4. Obter arquivo PDF (ex: via fetch)
5. Chamar const result = await processPdf(pdf) para obter pdfType e markdown
6. Se necessário, chamar await processPdfWithOcr(pdf) para OCR seletivo e verificar pagesRoutedToOcr

## Quando usar

- Processamento de PDFs no frontend
- Necessidade de OCR seletivo para performance
- Extração de texto estruturado de PDFs variados

## Cuidados

- Requer suporte a WebAssembly no navegador
- Tamanho do binário WASM pode impactar carregamento inicial
- API pode mudar; consultar README na referência

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DfpYbH4y0r_/) · Texto na imagem · 0:45
  > A do SR o era A OD
console. log(result.pdfType);  // "TextBased”, "Scanned", "ImageBa
console, log(result.markdown); // Markdown string or null

const ocr = avait processPdfWithocr(pdf); // selective OCR, off th
console. log(ocr.pagesRoutedToOcr) ;

Full API reference: napi/README.md
Browser WebAssembly

npm install efirecrawl/pdf-inspector-wasm 5]

import ânit, ( processPdf ) from 'efirecrawl/pdf-inspector-vasm'; (5)

avait init();

const response = avait fetch('/document. pdf"
const pdf = new UintBarray(avait response. arrayBuffer());
const result = processpdf(pdf);

console. tog(result. pdf…
