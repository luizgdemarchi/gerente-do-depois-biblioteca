---
id: "39e8318b-2e54-4870-9e9d-0bcce5e8373c"
titulo: "Utilizar modelo de visão open-source do NVIDIA com decodificação paralela de caixas"
categoria: "Visão Computacional"
prioridade: "alta"
tipo: "ideia"
etiquetas: ["NVIDIA", "Open Source", "Detecção de Objetos", "Performance"]
versao: 1
atualizado_em: "2026-11-09T15:17:56.237602+00:00"
---

# Utilizar modelo de visão open-source do NVIDIA com decodificação paralela de caixas

Obter um modelo de visão computacional significativamente mais rápido (até 10x) que os modelos tradicionais ao prever caixas inteiras de uma vez, em vez de pedaços sequenciais.

## Como aplicar

1. Acessar o modelo open-source no Hugging Face ou GitHub.
2. Implementar o mecanismo de decodificação paralela de caixas.
3. Testar o desempenho contra modelos como Qwen 3 VL.

## Quando usar

- Tarefas de detecção de objetos que exigem alta velocidade de inferência.

## Cuidados

- Requer acesso e conhecimento sobre a implementação do modelo específico da NVIDIA.
- Depende da infraestrutura de hardware adequada para rodar modelos de visão.

## De onde veio

- [Vídeo original](https://www.instagram.com/reel/DZctQddRkqv/) · Legenda da publicação
  > Comment “VISION” to get this new free vision model. 

NVIDIA just open-sourced a computer vision model that’s 10 times faster than top models.

And it’s kind of insane.

Most vision models today predict bounding boxes step by step.

Corner by corner, token by token.

But this model changes that.

It uses something called parallel box decoding.

So instead of predicting pieces,it predicts the entire box at once.

That’s why it’s up to 10x faster than models like Qwen 3 VL.

And they trained it on massive data.

Over 100 million queries and hundreds of millions of boxes.

It’s fully open source …
