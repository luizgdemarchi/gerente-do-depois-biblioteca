---
id: "2072ae75-0982-4425-a88c-c568dff3b065"
titulo: "Reescrever aplicativos lentos em Rust com verificação de comportamento"
categoria: "Desenvolvimento de Software"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["rust", "performance", "refatoração"]
versao: 1
atualizado_em: "2026-11-22T20:42:18.706424+00:00"
repositorio: "https://github.com/erkamyaman/rust-anything"
---

# Reescrever aplicativos lentos em Rust com verificação de comportamento

Aumentar drasticamente a performance de aplicações legadas, como o Prettier, migrando-as para Rust, mantendo a mesma saída de comportamento original.

## Como aplicar

1. Registrar o comportamento atual do app com diversos inputs de teste.
2. Reescrever o código em Rust peça por peça.
3. Verificar cada peça do código Rust contra o registro de comportamento original.

## Quando usar

- Quando um aplicativo existente é lento em execução.
- Ao migrar para Rust e precisar garantir a fidelidade do comportamento.

## Cuidados

- A reescrita deve ser incremental (peça por peça).
- É necessário um mecanismo de registro de testes de comportamento.

## Repositório

[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) · 7903 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

Rewrite your whole app in Rust, one piece at a time, checked against the original's recorded behavior at every step. CLIs, HTTP servers and libraries in TypeScript, Python, C, Go, Ruby and Java.

rust-anything é uma ferramenta que ajuda a reescrever aplicativos escritos em linguagens como Node.js, Python, C, Go, Ruby, Java ou Kotlin para Rust, garantindo que a nova versão em Rust mantenha exatamente o mesmo comportamento do original através de um processo de gravação e verificação.

### Como usar

1. Executar o processo de gravação no aplicativo original para capturar casos de borda e entradas.
2. Usar a ferramenta para gerar o código Rust e um wrapper, mantendo a API original acessível.
3. Reaplicar os casos gravados contra o código Rust gerado para verificação.
4. Finalizar o processo, transformando o aplicativo em uma versão pura em Rust após todas as verificações passarem.

### Requisitos

- Aplicativo legado em linguagens suportadas (Node.js/TS/JS, Python, C, Go, Ruby, Java, Kotlin)
- Ambiente de desenvolvimento compatível com as tecnologias de ponte (napi-rs, PyO3, wasm-bindgen)
- Ferramenta rust-anything instalada ou acessível

### Vale a pena?

É muito valioso para migrações críticas de performance, como a portabilidade do Prettier, pois garante fidelidade de comportamento byte a byte, mitigando riscos na modernização de código legado. Vale a pena guardar para projetos que exigem alta performance sem refatoração funcional.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:00–0:05
  > Make your slow-node app 19x faster by rewriting it in Rust, safely.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:07–0:11
  > First, it records what your app does today with many test inputs.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:11–0:15
  > Then you or your coding agent write the Rust one piece at a time.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:15–0:19
  > Each piece gets checked against that recording, so nothing changes quietly.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:19–0:22
  > When everything matches, your app runs fully on Rust.
