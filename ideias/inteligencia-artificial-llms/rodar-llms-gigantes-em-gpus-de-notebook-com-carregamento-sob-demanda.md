---
id: "26f8debf-461d-4e44-ad57-612a23413178"
titulo: "Rodar LLMs gigantes em GPUs de notebook com carregamento sob demanda"
categoria: "Inteligência Artificial / LLMs"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["opensource", "github", "ia", "devbr"]
versao: 1
atualizado_em: "2026-11-22T20:27:45.214410+00:00"
repositorio: "https://github.com/lyogavin/airllm"
---

# Rodar LLMs gigantes em GPUs de notebook com carregamento sob demanda

Permitir a execução de modelos de linguagem gigantes (ex: DeepSeek-V3 de 671B, Kimi K3 de quase 3T) em hardware de consumo (GPU de notebook) sem necessidade de placas de vídeo de alto custo.

## Como aplicar

1. Utilizar a técnica de carregamento de modelo sob demanda (streaming de disco)
2. Instalar a solução com um comando
3. Realizar a modificação necessária em uma linha de código

## Quando usar

- Desenvolvimento e experimentação com LLMs grandes
- Ambientes com restrição orçamentária de hardware

## Cuidados

- Requer o uso da ferramenta/repositório específico
- A otimização é feita sem quantização, destilação ou poda

## Repositório

[lyogavin/airllm](https://github.com/lyogavin/airllm) · 42953 estrelas

> Encontrado por busca pelo nome citado no vídeo; confira se é o projeto certo.

AirLLM 2.8T LLM inference with single 4GB GPU

AirLLM permite rodar modelos de linguagem gigantes (como DeepSeek-V3 de 671B e Kimi K3 de quase 3T) em hardware de consumo, como GPUs de notebook, sem precisar de quantização ou poda, através de carregamento sob demanda e técnicas de streaming.

### Como usar

1. Instalar o pacote AirLLM usando pip.
2. Importar a classe AutoModel do AirLLM.
3. Carregar o modelo passando o ID do repositório do Hugging Face ou o caminho local do modelo.
4. Executar a inferência com o modelo, semelhante a modelos transformer normais.

### Requisitos

- Python (implícito pela instalação via pip)
- GPU compatível (GPUs de notebook são suportadas)
- Dependências específicas dependendo do modelo (e.g., flash-attn para Kimi K3, CUDA 12 para certas otimizações).

### Vale a pena?

Vale muito a pena guardar, pois democratiza o acesso a LLMs extremamente grandes, tirando a dependência de hardware de ponta. É prático para testes, prototipagem e experimentação em ambientes de consumo.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Dfs_wRnGa1I/) · Fala · 0:00–0:04
  > Você não precisa mais gastar 30 mil reais numa placa de vídeo pra rodar uma IA gigante.
- [Vídeo original](https://www.instagram.com/reel/Dfs_wRnGa1I/) · Fala · 0:04–0:10
  > Esse repositório roda o DeepSync V3, um modelo de 671 bilhões de parâmetros gastando só 12
- [Vídeo original](https://www.instagram.com/reel/Dfs_wRnGa1I/) · Fala · 0:11–0:16
  > O mais novo da lista, o Kimi K3, quase 3 trilhões de parâmetros, roda em menos de 4
- [Vídeo original](https://www.instagram.com/reel/Dfs_wRnGa1I/) · Fala · 0:16–0:17
  > gigas de placa de vídeo.
- [Vídeo original](https://www.instagram.com/reel/Dfs_wRnGa1I/) · Fala · 0:18–0:22
  > Em vez de carregar o modelo inteiro de uma vez, ele carrega só a parte que está
- [Vídeo original](https://www.instagram.com/reel/Dfs_wRnGa1I/) · Fala · 0:22–0:25
  > sendo usada e troca o resto direto do disco, sob demanda.
- [Vídeo original](https://www.instagram.com/reel/Dfs_wRnGa1I/) · Fala · 0:31–0:36
  > Modelo gigante rodando numa GPU de notebook sem cortar qualidade.
