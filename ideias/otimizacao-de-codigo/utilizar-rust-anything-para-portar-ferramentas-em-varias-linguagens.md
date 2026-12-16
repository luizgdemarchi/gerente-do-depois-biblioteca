---
id: "54277b92-6c5d-49c9-a9bc-df833a470485"
titulo: "Utilizar Rust Anything para portar ferramentas em várias linguagens"
categoria: "Otimização de Código"
prioridade: "media"
tipo: "skill"
etiquetas: ["rust", "performance", "portabilidade"]
versao: 1
atualizado_em: "2026-11-22T20:41:05.905772+00:00"
repositorio: "https://github.com/erkamyaman/rust-anything"
---

# Utilizar Rust Anything para portar ferramentas em várias linguagens

Portar ferramentas existentes (como Prettier) para Rust, beneficiando-se do aumento de performance e mantendo a compatibilidade de saída.

## Como aplicar

1. Usar o Rust Anything para registrar o comportamento da ferramenta original.
2. Reescrever o código da ferramenta em Rust por partes.
3. Validar cada parte contra o registro de testes.

## Quando usar

- Ao otimizar ferramentas de linha de comando ou servidores.
- Quando a ferramenta suporta múltiplos idiomas (Python, Go, Ruby, Java).

## Cuidados

- A ferramenta deve ser passível de teste de comportamento.

## Repositório

[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) · 7902 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

Rewrite your whole app in Rust, one piece at a time, checked against the original's recorded behavior at every step. CLIs, HTTP servers and libraries in TypeScript, Python, C, Go, Ruby and Java.

rust-anything é uma ferramenta que permite reescrever aplicações de várias linguagens (como Node.js, Python, C, Go, Ruby, Java ou Kotlin) em Rust, garantindo que o novo código se comporte exatamente como o original. Ele não traduz código, mas sim prova a equivalência do rewrite, migrando o código gradualmente, peça por peça, até que a aplicação seja puramente em Rust.

### Como usar

1. Executar o comando de registro na aplicação original para capturar casos de teste e comportamentos de saída.
2. Usar o comando de ponte para gerar o código Rust e um wrapper, mantendo a API original acessível.
3. Reaplicar os casos registrados no código Rust para verificar se ele corresponde ao comportamento original.
4. Usar o comando de elevação para transformar gradualmente o aplicativo em um binário puro Rust, se todos os testes passarem.

### Requisitos

- A aplicação de origem em linguagens como Node.js, Python, C, Go, Ruby, Java ou Kotlin.
- Ambiente de desenvolvimento compatível com as linguagens de origem.
- Ferramentas de compilação e ambiente Rust.
- Dependências de ligação como napi-rs, PyO3 ou wasm-bindgen, dependendo da linguagem de origem.

### Vale a pena?

É muito valioso para projetos que necessitam de ganhos significativos de performance (como visto no exemplo do Prettier, 19x mais rápido) sem o risco de quebrar a funcionalidade existente. Vale a pena guardar se o objetivo for modernizar um codebase legada para Rust mantendo a integridade funcional.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:22–0:27
  > Prettier, the code formatter, got ported this way 19x faster, same output.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:27–0:31
  > It also handles Python, Go, Ruby, and Java apps.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Texto na imagem · 0:15
  > » O cttub-edampamantus x +

€ > C & githubcomerkamamanhustanythingsreadme Chinstall x O 1

README  Codeofconduct  Contributing  MiTlicense — Security More =

NIUE AUS atu se ves, UI VIU tv par, Unte iu pauta

Real project, same output as the

original Original With rustanything

Prettler 3.6.2, 2,360 ]S/TS files from the

12865 695: 19x faster
command line

Prettier, 6,305 Markdown files from the
command line

352s | 2255:15.6xfaster

|son-server, a whole Node server: mms  3SMBone53MB

memoryatidie binary

json-server, from start to first response. a 8totoms
ms
Fuse.js search over 50,000 strin…
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Legenda da publicação
  > Rewrite a slow app in Rust, one piece at a time, and check every piece against what the original did. Prettier ported this way ran 19x faster with the same output. More like this → gittrend.io

#rust #opensource #github #coding #developer #programming #performance #nodejs
