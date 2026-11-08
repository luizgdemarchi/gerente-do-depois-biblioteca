---
id: "26a2604b-b663-4019-b5a6-6404955ac64d"
titulo: "Rodar jogos de console nativamente no Windows sem emulador via recompilação estática"
categoria: "Desenvolvimento de Software/Gaming"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["opensource", "emulacao", "Vulkan", "nativo", "PC"]
versao: 1
atualizado_em: "2026-11-08T10:10:04.735054+00:00"
repositorio: "https://github.com/NotRexed/Hookshot"
---

# Rodar jogos de console nativamente no Windows sem emulador via recompilação estática

Permitir que jogos de console rodem diretamente em PCs com Windows, eliminando a necessidade de emuladores, oferecendo melhor performance.

## Como aplicar

1. Pegar os arquivos do jogo
2. Traduzir o código do jogo para C
3. Compilar um executável nativo para PC

## Quando usar

- Ao querer jogar títulos de console no PC sem a latência/overhead de emuladores

## Cuidados

- Requer processo de recompilação estática
- Implica recriação gráfica em Vulkan

## Repositório

[NotRexed/Hookshot](https://github.com/NotRexed/Hookshot) · 2119 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

A Native Recompilation Of The Legend Of Zelda: Ocarina Of Time Nintendo Switch 2 Remake

Hookshot permite rodar jogos de console, como The Legend of Zelda: Ocarina of Time para Nintendo Switch 2, nativamente no Windows e Linux, através de recompilação estática, traduzindo o código do jogo para C e reconstruindo gráficos em Vulkan, sem usar emuladores.

### Como usar

1. Baixar o HookshotBuilder ou o AppImage correspondente.
2. Extrair o builder e mantê-lo junto com a pasta de ferramentas.
3. Usar o builder para selecionar os arquivos do jogo (como .nup ou romfs/exefs), escolher a linguagem e iniciar a compilação.
4. Após a conclusão, executar o hookshot.exe (ou hookshot no Linux) no diretório de saída.
5. Para atualizar, obter a nova versão do builder/AppImage, e recompilar novamente usando a mesma cópia do jogo e pasta de saída, mantendo os saves.

### Requisitos

- Cópia própria do jogo de console.
- PC de 64 bits x86 (Windows/Linux).
- Para Linux: glibc 2.35 ou superior (ex: Ubuntu 22.04, Debian 12), driver Vulkan 1.3 com mesh shaders (Mesa ou NVIDIA).
- Para compilar sem builder: clang, lld (LLVM 23+), Python 3 com dependências específicas (lz4, numpy, capstone, unicorn, zstandard), FFmpeg dev e SDL2.

### Vale a pena?

Serve para rodar jogos de console nativamente no PC com melhor performance, eliminando a necessidade de emuladores. Vale a pena guardar se o usuário busca a máxima performance e controle sobre a execução, aceitando o processo de recompilação e o status experimental do projeto.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Dfda7R6lOm6/) · Fala · 0:00–0:04
  > Um jogo de console rodando direto no Windows sem usar emulador.
- [Vídeo original](https://www.instagram.com/reel/Dfda7R6lOm6/) · Fala · 0:04–0:08
  > Esse projeto faz o que chamam de recompilação estática.
- [Vídeo original](https://www.instagram.com/reel/Dfda7R6lOm6/) · Fala · 0:08–0:13
  > Ele pega os arquivos do jogo, traduz o código para C e cumpila um executável direto para
- [Vídeo original](https://www.instagram.com/reel/Dfda7R6lOm6/) · Fala · 0:14–0:19
  > Em vez de emular o videogame, ele recria a parte gráfica em Vulkan com suporte
- [Vídeo original](https://www.instagram.com/reel/Dfda7R6lOm6/) · Legenda da publicação
  > O Hookshot propõe rodar o jogo direto no Windows a partir de arquivos próprios, sem precisar de emulador. O sistema traduz o código para C e gera um executável nativo com gráficos em Vulkan. O link tá na bio: procura ZELDA no site.

#jogos #emulacao #opensource #github #gaming #pcgaming
