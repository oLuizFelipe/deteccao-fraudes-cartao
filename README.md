# 💳 Detecção de Fraudes em Cartões de Crédito

## Sobre o projeto

Este projeto tem como objetivo desenvolver modelos de Machine Learning capazes de identificar transações fraudulentas em cartões de crédito.

A partir de uma base de dados de transações financeiras, foram realizadas etapas de análise, preparação dos dados, treinamento e avaliação de modelos de classificação.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Etapas do projeto

1. Carregamento e exploração da base de dados.
2. Análise da distribuição entre transações normais e fraudulentas.
3. Tratamento e preparação dos dados.
4. Divisão dos dados em treinamento e teste.
5. Padronização das variáveis com StandardScaler.
6. Treinamento dos modelos de Machine Learning.
7. Avaliação e comparação dos resultados.

## Modelos utilizados

Foram treinados dois modelos de classificação:

- Regressão Logística (Logistic Regression)
- Random Forest

## Resultados

Os modelos foram avaliados utilizando Precision, Recall, F1-score e matriz de confusão.

| Métrica (fraudes) | Regressão Logística | Random Forest |
|---|---:|---:|
| Precision | 0.83 | 0.95 |
| Recall | 0.65 | 0.82 |
| F1-score | 0.73 | 0.88 |

O Random Forest apresentou os melhores resultados neste experimento, identificando 80 das 98 transações fraudulentas presentes no conjunto de teste.

## Conclusão

O projeto permitiu explorar técnicas de Machine Learning aplicadas à identificação de fraudes financeiras.

Entre os modelos testados, o Random Forest apresentou melhor desempenho, conseguindo identificar mais transações fraudulentas e gerar menos falsos positivos em comparação com a Regressão Logística.

O desenvolvimento também proporcionou aprendizado sobre análise de dados, preparação de variáveis, treinamento de modelos e avaliação de resultados.

## Aprendizados

- Manipulação de dados com Pandas.
- Análise exploratória de dados.
- Preparação e padronização de variáveis.
- Conceitos de classificação em Machine Learning.
- Avaliação de modelos utilizando métricas de desempenho.

---

**Projeto desenvolvido como parte dos estudos em Python e Machine Learning.**