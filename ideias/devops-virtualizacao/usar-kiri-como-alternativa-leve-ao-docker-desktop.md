---
id: "ecf1314a-61ce-4340-8151-651f3d2aee94"
titulo: "Usar Kiri como alternativa leve ao Docker Desktop"
categoria: "DevOps/Virtualização"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["docker", "rust", "opensource", "leveza"]
versao: 1
atualizado_em: "2026-11-07T19:20:40.158136+00:00"
repositorio: "https://github.com/libracoder/kiri"
---

# Usar Kiri como alternativa leve ao Docker Desktop

Substituir o Docker Desktop por uma solução mais leve, rápida e que economiza bateria, sem perder a compatibilidade com comandos Docker existentes.

## Como aplicar

1. Testar o Kiri em macOS, Windows ou Linux
2. Utilizar os mesmos comandos Docker habituais
3. Verificar a performance (memória em repouso e inicialização)

## Quando usar

- Programação em notebooks
- Ambientes onde o Docker Desktop causa lentidão ou consumo excessivo de recursos

## Cuidados

- Compatibilidade com arquivos compose existente
- Disponibilidade de Kiri no site para busca

## Repositório

[libracoder/kiri](https://github.com/libracoder/kiri) · 752 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

A small, fast container runtime for macOS, Windows and Linux

Kiri é um runtime de contêiner leve e rápido, desenvolvido em Rust, que serve como uma alternativa ao Docker Desktop e OrbStack. Ele executa imagens Docker, compatível com os comandos Docker CLI, Compose e buildx, mas com um consumo muito menor de recursos e inicialização mais rápida.

### Como usar

1. Baixar o instalador apropriado (.dmg, .msi, .deb/rpm) do site de releases.
2. Após a primeira abertura, Kiri configura o contexto Docker para usar Kiri.
3. Executar comandos Docker normalmente, especificando o contexto `kiri` (ex: `docker --context kiri run ...`).
4. Utilizar comandos específicos do Kiri para iniciar recursos adicionais, como um cluster Kubernetes (`kiri k8s start`) ou criar máquinas virtuais (`kiri machine create`).
5. Importar imagens, volumes e contêineres de ferramentas como Docker Desktop ou OrbStack usando `kiri import`.

### Requisitos

- Sistema operacional (macOS 14+, Windows 10/11, Linux)
- Para Windows, WSL 2 é necessário.
- Compatibilidade com comandos Docker existentes (CLI, Compose, buildx).

### Vale a pena?

É altamente recomendável guardar se o objetivo for substituir o Docker Desktop por uma solução mais eficiente em termos de desempenho (mais rápido e leve) sem sacrificar a compatibilidade com o ecossistema Docker padrão. A performance é significativamente superior a Docker Desktop.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Dfbz2kmjDa3/) · Fala · 0:00–0:03
  > Uma alternativa ao docker desktop que não trava seu computador.
- [Vídeo original](https://www.instagram.com/reel/Dfbz2kmjDa3/) · Fala · 0:03–0:09
  > O Kiri roda seus containers usando os mesmos comandos do docker que você já usa no dia-a-dia.
- [Vídeo original](https://www.instagram.com/reel/Dfbz2kmjDa3/) · Fala · 0:09–0:14
  > Ele gasta só 15 megas de memória em repouso e inicia containers em milissegundos.
- [Vídeo original](https://www.instagram.com/reel/Dfbz2kmjDa3/) · Fala · 0:14–0:18
  > Seus arquivos de compose continuam funcionando normalmente sem mudar nada.
- [Vídeo original](https://www.instagram.com/reel/Dfbz2kmjDa3/) · Legenda da publicação
  > Se o Docker Desktop costuma fazer seu computador decolar, o Kiri pode ser a troca perfeita. Ele roda em macOS, Windows e Linux usando os comandos que você já conhece, só que muito mais leve e rápido. O link tá na bio: procura DOCKER no site.

#docker #devops #programacao #desenvolvimento #opensource #rust #devs
