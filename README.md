# deteccao-fraude-cartao

Este projeto utiliza Machine Learning para identificar transações fraudulentas em um conjunto de dados de cartões de crédito.

## 1. Problema

O conjunto de dados é desbalanceado: aproximadamente 99,83% das transações são normais e apenas 0,17% são fraudes.

## 2. Preparação dos dados

- Análise da distribuição das classes.
- Aplicação de transformação logarítmica no valor das transações.
- Padronização dos dados.
- Divisão em 70% para treino e 30% para teste, mantendo a proporção das classes.
- Testes com Undersampling e SMOTE para balanceamento.

## 3. Comparação dos modelos
Foram testados três modelos: Logistic Regression, Random Forest e XGBoost. Para compará-los, utilizei as métricas de precisão, recall e F1-score, focando na identificação de fraudes. O recall foi priorizado, pois o objetivo é detectar o maior número possível de transações fraudulentas, mesmo que isso possa gerar alguns falsos positivos.

## 4. Limiar de decisão e SHAP

Foi definido um limiar de decisão de 0,30, em vez do padrão de 0,50, buscando identificar mais fraudes.

O SHAP foi utilizado para analisar quais variáveis mais influenciam as decisões do XGBoost. Os resultados ainda precisam ser gerados.

## 5. Alterações em relação à Expert

Foram incluídos testes com diferentes modelos, técnicas de balanceamento, ajuste do limiar de decisão, busca de hiperparâmetros e análise de explicabilidade com SHAP.
