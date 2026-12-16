---
id: "29920978-3838-47e8-b76b-f1f5bb04a976"
titulo: "Reescrever aplicativos lentos em Rust com verificação de comportamento"
categoria: "Desenvolvimento de Software"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["rust", "performance", "refatoração"]
versao: 1
atualizado_em: "2026-11-22T20:40:45.607804+00:00"
repositorio: "https://github.com/erkamyaman/rust-anything"
---

# Reescrever aplicativos lentos em Rust com verificação de comportamento

Aumentar drasticamente a performance de aplicações legadas, como o Prettier, migrando-as para Rust, mantendo a mesma saída original.

## Como aplicar

1. Registrar o comportamento atual do app com diversos inputs de teste.
2. Reescrever o código em Rust, por partes, auxiliado por um agente de codificação ou por um desenvolvedor.
3. Verificar cada parte do código Rust contra o registro de comportamento original.

## Quando usar

- Quando um aplicativo existente é lento em execução.
- Ao migrar para Rust e precisar garantir a fidelidade do comportamento.

## Cuidados

- Garantir que a nova implementação em Rust mantenha o mesmo output do original.

## Repositório

[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) · 7902 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

Rewrite your whole app in Rust, one piece at a time, checked against the original's recorded behavior at every step. CLIs, HTTP servers and libraries in TypeScript, Python, C, Go, Ruby and Java.

O rust-anything é uma ferramenta que permite reescrever aplicativos escritos em linguagens como Node.js, Python, C, Go, Ruby, Java ou Kotlin para Rust, garantindo que a nova versão em Rust mantenha exatamente a mesma saída do original, com verificação de comportamento passo a passo.

### Como usar

1. Executar o comando de 'record' para capturar o comportamento do aplicativo original em casos de teste e entradas fornecidas.
2. Usar o comando 'bridge' para gerar o código Rust e um wrapper, mantendo a API original acessível.
3. Reaplicar os casos gravados usando 'diff' para verificar se o código Rust gerado corresponde ao comportamento original.
4. Quando todas as verificações passarem, usar 'app lift' para transformar o aplicativo em uma aplicação pura em Rust.

### Requisitos

- Um aplicativo legado em linguagens suportadas (Node.js/TS/JS, Python, C, Go, Ruby, Java ou Kotlin).
- Um agente de codificação (humano ou IA) para escrever as partes em Rust.
- Ferramentas de integração com Rust como napi-rs, PyO3 e wasm-bindgen (implícito no funcionamento).

### Vale a pena?

É muito valioso para modernizar aplicações críticas de linguagens legadas para Rust, aproveitando os ganhos de performance (como no caso do Prettier, 19x mais rápido), sem o risco de quebrar a funcionalidade original. Vale muito a pena guardar para projetos de migração de performance e confiabilidade.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:00–0:05
  > Make your slow-node app 19x faster by rewriting it in Rust, safely.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:07–0:11
  > First, it records what your app does today with many test inputs.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:15–0:19
  > Each piece gets checked against that recording, so nothing changes quietly.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:19–0:22
  > When everything matches, your app runs fully on Rust.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Legenda da publicação
  > Rewrite a slow app in Rust, one piece at a time, and check every piece against what the original did. Prettier ported this way ran 19x faster with the same output. More like this → gittrend.io

#rust #opensource #github #coding #developer #programming #performance #nodejs
