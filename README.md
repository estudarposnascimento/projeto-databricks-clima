# Projeto Databricks Climático — Engenharia de Dados

## 1. Visão geral

Este projeto implementa um pipeline de Engenharia de Dados para coleta, armazenamento, tratamento, validação e análise de dados climáticos de cinco municípios do estado do Rio de Janeiro.

A solução utiliza a API histórica da **Open-Meteo** e a arquitetura Medallion, organizada nas camadas Landing, Bronze, Silver e Gold, utilizando Databricks, Apache Spark, Delta Lake e Unity Catalog.

O pipeline foi automatizado com Databricks Asset Bundles, permitindo a execução sequencial e controlada das etapas de processamento.

## 2. Objetivos

- Consumir dados climáticos de uma API REST.
- Armazenar os dados originais em formato JSON.
- Implementar uma arquitetura de dados em camadas.
- Aplicar padronização e transformação dos dados.
- Implementar regras de qualidade e identificação de rejeições.
- Utilizar MERGE para processamento incremental.
- Construir indicadores climáticos por município e por mês.
- Automatizar a execução por meio de Jobs.
- Versionar o projeto utilizando Git e GitHub.

## 3. Fonte de dados

**API:** Open-Meteo — Historical Weather API

Endereço: https://open-meteo.com/

Período analisado: 01/01/2023 a 31/12/2025.

Municípios:

| Município | Latitude | Longitude |
|---|---:|---:|
| Duque de Caxias | -22.7856 | -43.3117 |
| Rio de Janeiro | -22.9068 | -43.1729 |
| Niterói | -22.8832 | -43.1034 |
| Nova Iguaçu | -22.7592 | -43.4511 |
| Petrópolis | -22.5050 | -43.1789 |

Variáveis climáticas coletadas:

- Temperatura média diária.
- Temperatura máxima diária.
- Temperatura mínima diária.
- Precipitação acumulada.
- Chuva acumulada.
- Horas de precipitação.
- Código de condição climática.

Os dados são históricos e possuem frequência diária.

## 4. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Integração e desenvolvimento |
| Databricks | Ambiente de Engenharia de Dados |
| Apache Spark | Processamento distribuído |
| PySpark | Transformação dos dados |
| Delta Lake | Armazenamento em tabelas Delta |
| Unity Catalog | Governança e organização dos dados |
| Open-Meteo API | Fonte de dados climáticos |
| Databricks Asset Bundles | Implantação e gerenciamento do Job |
| Git | Controle de versão |
| GitHub | Repositório do projeto |
| Visual Studio Code | Ambiente de desenvolvimento |

## 5. Arquitetura de dados

O projeto utiliza a arquitetura Medallion, com quatro etapas principais.

### Landing — Dados originais

Responsável pela extração dos dados da API Open-Meteo.

Características:
- Consumo da API histórica.
- Coleta de cinco municípios.
- Três anos de dados por município.
- Armazenamento dos arquivos originais em JSON.
- Organização por município e ano.

Resultado:
- 15 arquivos JSON.
- 5.480 registros climáticos.

### Bronze — Dados brutos estruturados

Responsável pela leitura dos arquivos Landing e persistência dos dados em tabelas Delta.

Foram criadas cinco tabelas:

- `clima_duque_de_caxias`
- `clima_rio_de_janeiro`
- `clima_niteroi`
- `clima_nova_iguacu`
- `clima_petropolis`

Cada tabela contém 1.096 registros.

### Silver — Dados tratados e validados

Responsável pela padronização, tipagem, validação e consolidação dos dados.

Tabela principal:

`projeto_clima.silver.clima_diario`

Principais tratamentos:
- Conversão de datas e tipos numéricos.
- Padronização das colunas.
- Definição de chave lógica por município e data.
- Identificação de registros inválidos.
- Controle de duplicidades.
- Implementação de MERGE incremental.

Tabela de rejeições:

`projeto_clima.silver.rejeicoes`

Regras de qualidade:
- Município e data não podem ser nulos.
- Temperatura máxima não pode ser inferior à mínima.
- Precipitação e chuva não podem apresentar valores negativos.
- Não podem existir duplicidades por município e data.

Resultado da validação:
- 5.480 registros válidos.
- Nenhuma rejeição na carga validada.
- Nenhuma duplicidade identificada.

### Gold — Indicadores e agregações

Responsável pela disponibilização de dados consolidados para análises.

Tabelas criadas:

**Indicadores por município**

`projeto_clima.gold.indicadores_municipio`

Resultado: 5 registros, um para cada município.

**Resumo mensal**

`projeto_clima.gold.resumo_mensal`

Resultado: 180 registros, correspondentes a cinco municípios ao longo de 36 meses.

Foram realizadas reconciliações entre os dados Silver e Gold para validar os resultados das agregações.

## 6. Orquestração e automação

O pipeline foi configurado utilizando Databricks Asset Bundles.

Job:

`job_projeto_clima`

O Job possui oito tarefas:

1. Extração Landing.
2. Bronze — Duque de Caxias.
3. Bronze — Rio de Janeiro.
4. Bronze — Niterói.
5. Bronze — Nova Iguaçu.
6. Bronze — Petrópolis.
7. Silver.
8. Gold.

As tarefas possuem dependências configuradas para garantir que cada camada seja executada após a conclusão das etapas necessárias.

A implantação foi realizada com o Databricks CLI.

Comandos utilizados:

```bash
databricks bundle validate -t dev
databricks bundle plan -t dev
databricks bundle deploy -t dev
```

A primeira execução completa do Job foi concluída com status:

`Succeeded`

## 7. Resultados obtidos

| Indicador | Resultado |
|---|---:|
| Municípios analisados | 5 |
| Anos analisados | 3 |
| Dias por município | 1.096 |
| Arquivos JSON | 15 |
| Registros Landing | 5.480 |
| Registros Bronze | 5.480 |
| Registros Silver | 5.480 |
| Rejeições na carga validada | 0 |
| Indicadores municipais | 5 |
| Registros do resumo mensal | 180 |
| Tarefas do Job | 8 |
| Execução do Job | Succeeded |

## 8. Estrutura do projeto

```text
projeto-databricks-clima/
├── docs/
│   ├── arquitetura.md
│   ├── pipeline.md
│   ├── resultados_analiticos.md
│   └── decisoes_tecnicas.md
│
├── notebooks/
│   ├── 01_extracao_landing.ipynb
│   ├── 02_bronze.ipynb
│   ├── 03_silver.ipynb
│   └── 04_gold.ipynb
│
├── resources/
│   └── clima_job.yml
│
├── databricks.yml
├── .gitignore
└── README.md
```

## 9. Como executar

### Pré-requisitos

- Conta e Workspace Databricks.
- Visual Studio Code.
- Git.
- Databricks CLI.
- Repositório do projeto.

### Configuração de autenticação

Configure um perfil de autenticação para o Workspace Databricks:

```bash
databricks auth login --host https://SEU-WORKSPACE --profile CLIMA
```

### Validar o Bundle

```bash
databricks bundle validate -t dev
```

### Planejar a implantação

```bash
databricks bundle plan -t dev
```

### Implantar o Job

```bash
databricks bundle deploy -t dev
```

Após a implantação, acesse Jobs & Pipelines no Databricks e execute o Job `job_projeto_clima`.

## 10. Repositório

GitHub:

https://github.com/estudarposnascimento/projeto-databricks-clima

## 11. Considerações finais

O projeto demonstra a implementação de um pipeline de Engenharia de Dados utilizando tecnologias modernas de processamento e armazenamento.

Foram aplicados conceitos de ingestão de APIs REST, arquitetura Medallion, processamento com Spark, tabelas Delta, qualidade de dados, processamento incremental, agregações analíticas, governança e orquestração.

A execução automatizada e a validação dos resultados demonstram a integração entre as diferentes etapas do pipeline.

---

**Projeto desenvolvido para fins de estudo, prática e demonstração de conhecimentos em Engenharia de Dados.**

## Dashboard Climático – Municípios do RJ

Foi desenvolvido e publicado um Dashboard no Databricks AI/BI para apresentação dos resultados da análise climática de cinco municípios do estado do Rio de Janeiro, considerando dados históricos de 2023 a 2025.

### Componentes desenvolvidos

O Dashboard contém:

- **3 cartões de indicadores (KPIs):** apresentação de métricas resumidas da análise climática.
- **3 gráficos analíticos:** visualização e comparação dos dados climáticos.

### Plataforma e tecnologias

- Databricks AI/BI Dashboards.
- Consultas SQL.
- Tabelas analíticas da camada Gold.

### Status

Dashboard criado e publicado com sucesso no Databricks.