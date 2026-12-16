---
id: "b5da8cc5-da9c-420d-8be6-ed34f3bb2ccd"
titulo: "Utilizar o repositório GaraK para testes de segurança em LLMs"
categoria: "Cibersegurança/IA"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["GaraK", "LLMs", "Teste de Segurança", "Inteligência Artificial"]
versao: 1
atualizado_em: "2026-11-22T20:26:23.910381+00:00"
repositorio: "https://github.com/NVIDIA/garak"
---

# Utilizar o repositório GaraK para testes de segurança em LLMs

Testar a segurança de Modelos de Linguagem Grande (LLMs) utilizando o framework GaraK, que integra inteligência artificial.

## Como aplicar

1. Consultar o repositório GaraK no GitHub
2. Instalar a ferramenta na máquina de trabalho
3. Executar testes de segurança em LLMs

## Quando usar

- Ao precisar testar a segurança de sistemas baseados em LLMs

## Cuidados

- Requer conhecimento básico de cibersegurança

## Repositório

[NVIDIA/garak](https://github.com/NVIDIA/garak) · 10131 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

the LLM vulnerability scanner

GaraK é um kit de avaliação e red-teaming para IA Generativa que testa a segurança de Modelos de Linguagem Grande (LLMs) contra vulnerabilidades como alucinação, vazamento de dados, injeção de prompt, toxicidade e jailbreaks, utilizando sondas estáticas, dinâmicas e adaptativas.

### Como usar

1. Instalar GaraK via pip do PyPI ou clonar o repositório para desenvolvimento.
2. Executar o comando `garak` especificando o alvo do modelo (ex: Hugging Face, OpenAI, Replicate) usando `--target_type` e `--target_name`.
3. Opcionalmente, especificar sondas específicas usando `--spec`.
4. Analisar os resultados, que são exibidos no console e salvos em arquivos de log JSONL.

### Requisitos

- Python (versão 3.11 a 3.14 é sugerida para ambiente Conda).
- Acesso à API de modelos (ex: OpenAI API Key, se necessário).
- Modelos de LLM acessíveis via Hugging Face, Replicate, OpenAI, AWS Bedrock, LiteLLM ou GGUF.
- O GaraK é um utilitário de linha de comando (CLI).

### Vale a pena?

Serve para identificar falhas de segurança em aplicações baseadas em LLMs, auxiliando na mitigação de riscos antes da produção. Vale a pena guardar para quem trabalha com segurança de IA ou desenvolvimento responsável de LLMs.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Dfu6D_yBCTt/) · Fala · 0:06–0:11
  > O Garaque, rapaziada, é o repositório, um dos mais utilizados para fazer segurança
- [Vídeo original](https://www.instagram.com/reel/Dfu6D_yBCTt/) · Fala · 0:11–0:16
  > cybernética, para trabalhar com cyber segurança e utiliza inteligência artificial para isso.
- [Vídeo original](https://www.instagram.com/reel/Dfu6D_yBCTt/) · Texto na imagem · 0:00
  > E NVIDIA / garak

Di Parques O Aco

E

A framework for testing
tes

the security of LIM

E tis com Di gue

<< nvidia garak

A framework for testing the security of LLMs.
- [Vídeo original](https://www.instagram.com/reel/Dfu6D_yBCTt/) · Texto na imagem · 0:15
  > << nviDia garak

A framework for testing the security of LLMs.

e utiliza inteligência artificial
pra isso
- [Vídeo original](https://www.instagram.com/reel/Dfu6D_yBCTt/) · Texto na imagem · 0:30
  > &B NVIDIA / garak

<SnviDia garak

A framework for testing the security of LLMs.

pra'achar vulnerabilidades em
sistemas
