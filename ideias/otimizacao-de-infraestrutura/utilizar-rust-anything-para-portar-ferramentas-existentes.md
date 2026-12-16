---
id: "4deb27d8-5627-46f5-b113-aa0062128e2f"
titulo: "Utilizar Rust Anything para portar ferramentas existentes"
categoria: "Otimização de Infraestrutura"
prioridade: "media"
tipo: "ideia"
etiquetas: ["prettier", "rust", "performance"]
versao: 1
atualizado_em: "2026-11-22T20:42:40.309080+00:00"
repositorio: "https://github.com/erkamyaman/rust-anything"
---

# Utilizar Rust Anything para portar ferramentas existentes

Portar ferramentas comuns, como Prettier, para Rust, alcançando melhorias de desempenho significativas (ex: 19x mais rápido) mantendo a saída idêntica.

## Como aplicar

1. Executar o registro de comportamento da ferramenta original.
2. Implementar a versão em Rust gradualmente, validando contra o registro.
3. Verificar a performance e a igualdade de saída.

## Quando usar

- Ao otimizar ferramentas de linha de comando ou processamento de arquivos.
- Quando se busca portabilidade de linguagens como Node.js, Python, Go, Ruby e Java para Rust.

## Cuidados

- Dependência da ferramenta Rust Anything.
- Requer a capacidade de registrar entradas de teste.

## Repositório

[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) · 7903 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

Rewrite your whole app in Rust, one piece at a time, checked against the original's recorded behavior at every step. CLIs, HTTP servers and libraries in TypeScript, Python, C, Go, Ruby and Java.

rust-anything é uma ferramenta que automatiza a portabilidade de aplicações escritas em outras linguagens (como Node.js, Python, C, Go, Ruby, Java ou Kotlin) para Rust. Ele não traduz código, mas sim registra o comportamento original de um aplicativo e, em seguida, guia um agente de código para reescrever partes em Rust, verificando byte a byte se o novo código replica exatamente a saída do original antes de prosseguir para o próximo trecho.

### Como usar

1. Executar o comando 'record' para rodar a aplicação original e capturar todos os casos de teste e saídas.
2. Usar o comando 'bridge' para gerar o *crate* Rust e um *wrapper* que mantém a API original.
3. O agente de código (ou o usuário) escreve a lógica em Rust, sendo guiado pelas gravações.
4. Executar o comando 'diff' para replicar todos os casos registrados contra a versão em Rust, garantindo a equivalência.
5. Quando todos os testes passarem, usar 'app lift' para transformar a aplicação em um projeto puramente Rust, sem alterar o original.

### Requisitos

- A aplicação original em linguagens suportadas (Node.js/TS/JS, Python, C, Go, Ruby, Java ou Kotlin).
- Um agente de código (humano ou IA) para escrever o código Rust.
- Ferramentas de compilação e ambiente Rust.
- Dependências de ligação entre linguagens (como napi-rs, PyO3, wasm-bindgen).

### Vale a pena?

É muito valioso para engenheiros que precisam migrar legados para Rust, pois garante a paridade funcional byte a byte, mitigando riscos de regressão. O exemplo de portar Prettier 19x mais rápido demonstra ganhos de desempenho práticos. Vale muito a pena guardar como ferramenta de migração segura.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:22–0:27
  > Prettier, the code formatter, got ported this way 19x faster, same output.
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
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Fala · 0:27–0:31
  > It also handles Python, Go, Ruby, and Java apps.
- [Vídeo original](https://www.instagram.com/reel/Df8kTuNGXIM/) · Legenda da publicação
  > Rewrite a slow app in Rust, one piece at a time, and check every piece against what the original did. Prettier ported this way ran 19x faster with the same output. More like this → gittrend.io

#rust #opensource #github #coding #developer #programming #performance #nodejs
