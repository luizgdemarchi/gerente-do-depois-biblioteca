---
id: "b0fd5ae0-9993-4941-a53e-5a37c8cc5071"
titulo: "Inferência com AirLLM e modelos Hugging Face"
categoria: "Machine Learning/NLP"
prioridade: "media"
tipo: "ideia"
etiquetas: ["AirLLM", "HuggingFace", "Inferência", "LLM"]
versao: 1
atualizado_em: "2026-11-22T20:29:05.414045+00:00"
---

# Inferência com AirLLM e modelos Hugging Face

Executar inferência de modelos de transformador, como o 'Quen/Quen3-328', utilizando a biblioteca AirLLM.

## Como aplicar

1. Inicializar AirLLMLIama2
2. Passar o ID do modelo Hugging Face ou o caminho local
3. Realizar a inferência como em um modelo transformer comum

## Quando usar

- Ao utilizar modelos de transformador que podem ser referenciados por ID do Hugging Face

## Cuidados

- Pode ser necessário especificar o caminho para salvar shards se for o caso

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/Dfs_wRnGa1I/) · Texto na imagem · 0:30
  > README — Apache-2.0 license

2. Inference
Then, initialize AirLLMLIama2, pass in the huggingf

model being used, or the local path, and inference
similar to a regular transformer model

(You can also specify the path to save the splitted ta
through layer.shards. saving. path when init AirLLMLla)

from airllm import Autofodel [is]

MAX LENGTH = 128
* just pass a hugging face repo id — works with alme
model = Autofodel. from pretrained("Quen/Quen3-328”)

h The exact same one Line;
1.from pretrained(”"Quen/Quena -225B:
AutoModel, from pretrained("deepseek-ai/Deep

* go bigger ui
gmodel = autorio
…
