# Pipeline de Execução — Projeto Databricks Climático

## 1. Objetivo

Documentar o fluxo de execução do pipeline de Engenharia de Dados, desde a extração dos dados climáticos até a geração das tabelas analíticas.

## 2. Fluxo de execução

### Etapa 1 — Extração e Landing

Notebook: `01_extracao_landing.ipynb`

- Consulta à Open-Meteo Historical Weather API.
- Extração dos dados de cinco municípios.
- Coleta do período de 2023 a 2025.
- Armazenamento dos arquivos JSON na Landing.

Resultado: 15 arquivos JSON e 5.480 registros diários.

### Etapa 2 — Processamento Bronze

Notebook: `02_bronze.ipynb`

- Leitura dos arquivos JSON.
- Processamento parametrizado por município.
- Gravação dos dados em tabelas Delta.
- Separação dos dados por município.

Resultado: cinco tabelas Bronze, com 1.096 registros cada.

### Etapa 3 — Tratamento Silver

Notebook: `03_silver.ipynb`

- Padronização dos campos.
- Conversão dos tipos de dados.
- Validação de qualidade.
- Identificação de duplicidades e registros inválidos.
- Registro de rejeições.
- Atualização incremental utilizando MERGE.

Resultado: tabela Silver consolidada com 5.480 registros válidos.

### Etapa 4 — Consolidação Gold

Notebook: `04_gold.ipynb`

- Agregação dos indicadores por município.
- Consolidação dos resultados mensais.
- Comparação anual de precipitação.
- Disponibilização dos dados para consultas analíticas.

Tabelas principais:
- `projeto_clima.gold.indicadores_municipio`
- `projeto_clima.gold.resumo_mensal`
- `projeto_clima.gold.comparativo_anual_precipitacao`

## 3. Orquestração

A execução foi configurada no Databricks Jobs, com dependências entre as tarefas.

Sequência:
1. Extração Landing.
2. Bronze — Duque de Caxias.
3. Bronze — Rio de Janeiro.
4. Bronze — Niterói.
5. Bronze — Nova Iguaçu.
6. Bronze — Petrópolis.
7. Silver.
8. Gold.

As tarefas Bronze são executadas antes da camada Silver, que por sua vez antecede a Gold.

## 4. Resultado da execução

O pipeline foi executado com sucesso no Databricks Jobs, com status `Succeeded`.

## 5. Consumo analítico

Os dados consolidados são utilizados em consultas SQL e no Dashboard Climático do Databricks AI/BI.