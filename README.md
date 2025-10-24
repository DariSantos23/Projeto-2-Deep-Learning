# Projeto 2 Deep Learning
### Dariush Tahzibi Santos   :panda_face:  Panda Ufscar
---

Este projeto implementa e compara modelos de redes neurais recorrentes (RNN e LSTM) aplicados à análise de sentimentos de textos utilizando o conjunto de dados IMDB. O objetivo é avaliar o desempenho de arquiteturas recorrentes simples versus variantes com memória de longo prazo (LSTM).

## Objetivos:
- Compreender e implementar redes RNN e LSTM em PyTorch.  
- Aplicar essas redes ao problema de **classificação de sentimentos** no dataset **IMDB**.  
- Avaliar e comparar métricas de desempenho e curvas de aprendizado.  
- Investigar o impacto das arquiteturas na **estabilidade e generalização** do modelo.  

##  Os Conceitos:

- **RNN (Recurrent Neural Network):** aprende dependências em sequências curtas, mas sofre com o problema do gradiente.  
- **LSTM (Long Short-Term Memory):** introduz portas de controle que preservam informações por mais tempo, resolvendo o problema de longo prazo.


## Resultados Esperados:

- O modelo **LSTM** apresenta melhor desempenho que o **RNN simples**, principalmente em sequências longas.  
- As curvas de aprendizado indicam maior estabilidade e menor overfitting.  
- Demonstração prática do ganho de performance com arquiteturas recorrentes avançadas.

## Fundamentação Teórica

### 🔹 RNN 

As RNNs processam dados sequenciais **passando o estado oculto de uma etapa para a seguinte**, permitindo aprendizado temporal.  
Entretanto, conforme a sequência cresce, o gradiente tende a desaparecer ou explodir, dificultando o aprendizado de dependências longas.

### 🔹 LSTM 

As LSTMs adicionam **portas de entrada, esquecimento e saída**, que controlam o fluxo de informações dentro da célula de memória.  
Essas portas permitem que o modelo **retenha informações relevantes por períodos mais longos**, resolvendo o problema do gradiente desaparecente.

## Enxergando as Arquiteturas

#### 1. RNN Simples
- Camada de `Embedding` para representar as palavras em vetores densos.  
- Camada `nn.RNN` para processar as sequências.  
- Camada totalmente conectada (`Linear`) para gerar a predição final (positivo/negativo).

#### 2. LSTM
- Estrutura similar à RNN, mas com substituição da camada recorrente por `nn.LSTM`.  
- Possui cédulas de memória e portas de controle, permitindo aprendizado de dependências de longo prazo.  

---

## 📊 Resultados e Discussão

Durante os experimentos, observou-se que:

| Modelo | Acurácia Treino | Acurácia Validação | Observações |
|--------|------------------|--------------------|-------------|
| RNN Simples | ~83% | ~78% | Desempenho aceitável, mas instável em sequências longas |
| LSTM | ~89% | ~86% | Aprendizado mais estável e melhor generalização |

### 💬 Análise

- A **RNN simples** tende a perder informação após várias etapas temporais, prejudicando a compreensão de contexto.
- A **LSTM**, por sua estrutura interna, **mantém informações relevantes** ao longo do tempo, resultando em um modelo mais robusto e preciso.
- As curvas de aprendizado indicam **menor oscilação** e **melhor convergência** no modelo LSTM.

---

