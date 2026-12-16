---
id: "1172d87f-7479-4b80-8ece-ed6df559b587"
titulo: "Substituir Docker Desktop por Kiri para contêineres mais leves e rápidos"
categoria: "DevOps/Contêineres"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["Rust", "Docker", "Leveza", "Performance"]
versao: 1
atualizado_em: "2026-11-24T14:48:59.907144+00:00"
repositorio: "https://github.com/libracoder/kiri"
---

# Substituir Docker Desktop por Kiri para contêineres mais leves e rápidos

Executar contêineres Docker de forma mais eficiente, utilizando menos recursos de RAM e atingindo inicializações até 80x mais rápidas que o Docker Desktop.

## Como aplicar

1. Considerar a substituição do Docker Desktop
2. Instalar e configurar o Kiri
3. Testar a execução de comandos Docker existentes com Kiri

## Quando usar

- Em ambientes onde o uso de RAM é restritivo
- Ao precisar de inicialização de contêineres extremamente rápida

## Cuidados

- Compatibilidade com o ecossistema Docker existente

## Repositório

[libracoder/kiri](https://github.com/libracoder/kiri) · 12846 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

A small, fast container runtime for macOS, Windows and Linux with free Ngrok alternative

Kiri é um runtime de contêiner leve e rápido, escrito em Rust, projetado para substituir o Docker Desktop, oferecendo inicializações muito mais rápidas e menor consumo de recursos, enquanto mantém a compatibilidade com os comandos Docker, Compose e buildx.

### Como usar

1. Verifique os requisitos do sistema.
2. Instale o Kiri usando o Homebrew no macOS ou baixe o instalador (.dmg, .msi, .deb/rpm) do site.
3. Ao abrir pela primeira vez, configure o contexto Docker para 'kiri'.
4. Execute um contêiner de teste usando o comando 'docker --context kiri run'.
5. Use comandos como 'docker --context kiri compose up -d' ou comandos nativos do Kiri como 'kiri k8s start'.

### Requisitos

- macOS 14 ou posterior (Apple silicon ou Intel)
- Windows 10 ou 11 com WSL 2 (x86-64 ou Arm)
- Linux (Ubuntu, Fedora ou outros)

### Vale a pena?

Vale muito a pena, especialmente para desenvolvedores que buscam um ambiente de contêiner mais leve e com inicializações drasticamente mais rápidas que o Docker Desktop, mantendo a compatibilidade total com ferramentas Docker existentes. É ideal para otimizar o fluxo de trabalho local.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DgFi7eeBYfR/) · Fala · 0:01–0:06
  > Kiri is a tiny Rust container runtime that starts containers up to 80 times faster, uses
- [Vídeo original](https://www.instagram.com/reel/DgFi7eeBYfR/) · Fala · 0:06–0:11
  > just 15 megabytes of RAM at idle, and shares any local port online with one command.
- [Vídeo original](https://www.instagram.com/reel/DgFi7eeBYfR/) · Legenda da publicação
  > Docker Desktop eats your RAM for breakfast! 🦀 Kiri is a lightweight Rust replacement for Mac, Windows, and Linux that runs your existing Docker commands up to 80x faster—and even packs a free Ngrok alternative (kiri share) built right in.

​👇 Drop "KIRI" in the comments for the GitHub repo!

​#Docker #DevOps #RustLang #OpenSource
