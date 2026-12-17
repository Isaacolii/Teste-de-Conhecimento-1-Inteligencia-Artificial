# Previsão de Valor de Empréstimo com Regressão Linear

Modelo de regressão linear múltipla que estima quanto uma fintech pode oferecer de empréstimo a um novo cliente, a partir de idade, renda, score de crédito e histórico de pagamentos.

## Sobre

Uma fintech quer automatizar parte da análise de crédito. O notebook usa a base histórica de **50.000 clientes** e segue as etapas de um projeto de ciência de dados:

| Etapa | O que faz |
|---|---|
| 1–3. Dados | Carrega a base, confere ausentes e duplicados (nenhum) e mede a correlação de cada variável com o valor do empréstimo |
| 4. Preparação | Separa 70% para treino (35.000) e 30% para teste (15.000) |
| 5. Modelo | Treina a regressão linear com as quatro variáveis ao mesmo tempo |
| 6–7. Avaliação | Calcula MAE, RMSE e R² e compara valores reais e previstos |
| 8. Previsão | Estima o empréstimo de um cliente novo e confere com clientes parecidos da base |
| 9. Conclusão | Responde se o modelo é adequado e aponta seus limites |

## Resultado

| Métrica | Valor |
|---|---|
| R² | **0,9216**: o modelo explica cerca de 92% da variação dos empréstimos |
| MAE | R$ 3.039,13, perto de 10% do empréstimo médio (R$ 31.870,91) |
| RMSE | R$ 4.081,07 |
| Erro de até R$ 5.000 | 82,6% das previsões |

A renda mensal é a variável mais ligada ao valor do empréstimo (correlação de 0,887).

**Exemplo:** cliente de 29 anos, renda de R$ 5.500, score 680 e histórico 88. O modelo sugere **R$ 27.771,85**. Os 595 clientes parecidos da base receberam em média R$ 28.046,10.

## Tecnologias

Python · pandas · scikit-learn · Matplotlib · Jupyter

## Como executar

1. Abra `Teste_de_Conhecimento_1_IA.ipynb` no [Google Colab](https://colab.research.google.com/) ou no Jupyter.
2. Deixe `base_credito.csv` na mesma pasta. No Colab, envie o arquivo pela aba **Arquivos**.
3. Execute todas as células.

## Estrutura

```
Teste_de_Conhecimento_1_IA.ipynb   código, análise, gráficos, métricas, previsão e conclusão
base_credito.csv                   base histórica de crédito (50.000 linhas)
```

## Contexto

Teste de Conhecimento 1 da disciplina **Inteligência Artificial** — Sistemas de Informação, Universidade Federal do Amapá (Unifap), 2026.2.
