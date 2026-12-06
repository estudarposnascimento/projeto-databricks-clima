# Arquitetura do Projeto Databricks Climático

## 1. Visão geral

O projeto tem como objetivo realizar a ingestão, o processamento, a transformação e a análise de dados climáticos históricos de cinco municípios do estado do Rio de Janeiro.

O período analisado compreende 2023 a 2025, utilizando dados da Open-Meteo Historical Weather API.

## 2. Municípios analisados

- Duque de Caxias
- Rio de Janeiro
- Niterói
- Nova Iguaçu
- Petrópolis

## 3. Fonte de dados

A fonte utilizada foi a Open-Meteo Historical Weather API, que disponibiliza informações meteorológicas históricas.

Entre as variáveis coletadas estão:

- Temperatura média, máxima e mínima.
- Precipitação acumulada.
- Volume de chuva.
- Horas de precipitação.
- Código de condição meteorológica.

## 4. Arquitetura Medallion

### Bronze — Ingestão

Responsável por armazenar os dados brutos recebidos da API.

Foram utilizados arquivos JSON na área Landing e tabelas Delta separadas por município.

### Silver — Tratamento

Responsável pela padronização e qualidade dos dados.

Foram realizadas conversões de tipos, validações, identificação de duplicidades, registro de rejeições e operações MERGE para atualização dos registros.

### Gold — Análise

Responsável pela disponibilização de dados consolidados para análise.

Foram desenvolvidas tabelas de indicadores por município, resumos mensais e comparativos anuais de precipitação.

## 5. Orquestração

A execução do pipeline foi organizada com Databricks Jobs, contemplando a extração, o processamento Bronze, Silver e Gold.

O Databricks Asset Bundles foi utilizado para estruturar e implantar os recursos do projeto.

## 6. Visualização

Foi criado e publicado um Dashboard no Databricks AI/BI, contendo três cartões de indicadores (KPIs) e três gráficos analíticos.

As consultas SQL utilizam os dados tratados e consolidados do projeto.

## 7. Tecnologias utilizadas

- Python
- Databricks
- Apache Spark
- Delta Lake
- SQL
- Open-Meteo API
- Databricks Jobs
- Databricks Asset Bundles
- Git e GitHub

## 8. Resultado

O projeto implementou um fluxo de Engenharia de Dados baseado na arquitetura Medallion, desde a ingestão dos dados climáticos até sua disponibilização para análise e visualização.