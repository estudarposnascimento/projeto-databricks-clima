# Projeto Databricks Clima

## Da API à Gold — Engenharia de Dados com Databricks

### 1. Objetivo

Desenvolver um pipeline de Engenharia de Dados utilizando uma API pública de informações meteorológicas, aplicando arquitetura Medallion, processamento distribuído e boas práticas de qualidade e governança de dados.

### 2. Pergunta de negócio

Como as condições climáticas variam entre municípios do estado do Rio de Janeiro, e quais municípios apresentam maior volume de precipitação?

### 3. Fonte de dados

- API: Open-Meteo
- Site: https://open-meteo.com/
- Formato de origem: JSON
- Dados: temperatura, precipitação e informações meteorológicas diárias.
- Período proposto: 2023 a 2025.

### 4. Tecnologias

- Databricks Free Edition
- Python
- PySpark
- SQL
- Delta Lake
- Unity Catalog
- Databricks Asset Bundles
- Git e GitHub

### 5. Arquitetura

O projeto utilizará a arquitetura Medallion:

**Landing:** armazenamento dos arquivos JSON originais.

**Bronze:** ingestão dos dados brutos em tabelas Delta.

**Silver:** padronização, tipagem, contratos, controle de versões e regras de qualidade.

**Gold:** disponibilização de indicadores e agregações para análise de negócio.

### 6. Municípios analisados

- Duque de Caxias — RJ
- Rio de Janeiro — RJ
- Niterói — RJ
- Nova Iguaçu — RJ
- Petrópolis — RJ

### 7. Indicadores de negócio

1. Precipitação acumulada por município.
2. Temperatura média mensal.
3. Temperatura mínima e máxima.
4. Quantidade de dias com chuva.
5. Ranking de precipitação entre municípios.

### 8. Boas práticas de Engenharia de Dados

- Idempotência no processamento.
- MERGE com controle de versão.
- Contratos explícitos de dados.
- Data Quality com regras documentadas.
- Rastreabilidade da ingestão.
- Conferência dos registros entre camadas.
- Automação por Jobs.
- Versionamento do código pelo GitHub.

### 9. Estrutura de dados

Catálogo: `projeto_clima`

Schemas:
- `bronze`
- `silver`
- `gold`

Volume:
- `landing`

### 10. Status do projeto

Em desenvolvimento.

Projeto acadêmico de Engenharia de Dados, com implementação progressiva das etapas de ingestão, transformação, validação, disponibilização e orquestração.