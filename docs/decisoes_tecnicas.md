# Decisões Técnicas e Tecnologias Utilizadas

## 1. Objetivo

Este documento registra as principais decisões técnicas adotadas no desenvolvimento do projeto de engenharia e análise de dados climáticos, desde a extração dos dados até a disponibilização dos indicadores e do dashboard.

## 2. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Databricks | Ambiente de desenvolvimento e processamento de dados |
| Apache Spark | Processamento e transformação dos dados |
| Delta Lake | Armazenamento das tabelas nas camadas do projeto |
| Unity Catalog | Organização e governança dos dados |
| Databricks Workflows / Jobs | Orquestração e execução automatizada do pipeline |
| Databricks Asset Bundles | Configuração e implantação dos recursos do projeto |
| SQL | Consultas, validações e criação dos indicadores |
| Open-Meteo API | Fonte dos dados meteorológicos |
| Visual Studio Code | Desenvolvimento e organização dos arquivos |
| Databricks CLI | Validação e implantação do projeto |
| Git e GitHub | Versionamento e armazenamento do código-fonte |

## 3. Decisões de arquitetura

### 3.1 Arquitetura Medallion

Foi adotada a arquitetura Medallion, dividida em três camadas:

- **Bronze:** armazenamento dos dados extraídos da fonte original.
- **Silver:** padronização, tipagem, tratamento e validação dos dados.
- **Gold:** consolidação dos indicadores e disponibilização dos dados para análise.

Essa arquitetura facilita a organização, a rastreabilidade e a manutenção do pipeline.

### 3.2 Fonte de dados

Foi escolhida a API histórica da Open-Meteo por disponibilizar dados meteorológicos sem necessidade de chave de autenticação.

O projeto considera cinco municípios do estado do Rio de Janeiro, com dados diários de 2023 a 2025.

### 3.3 Período de análise

Foi definido o período de 01/01/2023 a 31/12/2025, permitindo comparar os indicadores meteorológicos entre os municípios e os diferentes anos.

### 3.4 Armazenamento e organização

Foi utilizado o Unity Catalog para organizar os dados em um catálogo e três schemas:

- `projeto_clima.bronze`
- `projeto_clima.silver`
- `projeto_clima.gold`

Os arquivos de origem são armazenados no Volume:

`projeto_clima.bronze.landing`

As tabelas processadas são armazenadas no formato Delta.

## 4. Decisões de qualidade e integridade

Foram implementadas validações para verificar:

- Ausência de município ou data.
- Consistência entre temperatura máxima e mínima.
- Valores negativos de precipitação e chuva.
- Duplicidades considerando município e data.
- Integridade dos registros entre as camadas.

Também foi criada uma tabela de rejeições para registrar eventuais registros inválidos.

Na camada Silver, foi utilizado o comando MERGE para inserir novos registros e atualizar registros existentes quando a informação recebida fosse mais recente.

## 5. Orquestração do pipeline

Foi criado um Job no Databricks com oito tarefas:

1. Extração dos dados para Landing.
2. Carga Bronze de Duque de Caxias.
3. Carga Bronze do Rio de Janeiro.
4. Carga Bronze de Niterói.
5. Carga Bronze de Nova Iguaçu.
6. Carga Bronze de Petrópolis.
7. Processamento Silver.
8. Processamento Gold.

As tarefas foram organizadas por dependências, garantindo que a camada Silver seja executada após as cargas Bronze e que a Gold seja executada após a Silver.

## 6. Implantação e versionamento

Foi utilizado o Databricks Asset Bundles para configurar e implantar o Job no ambiente de desenvolvimento.

O Git foi utilizado para controlar as alterações do projeto, enquanto o GitHub foi utilizado para armazenar o repositório e sua documentação.

## 7. Visualização dos dados

Foi desenvolvido e publicado um dashboard utilizando o Databricks AI/BI.

O dashboard apresenta:

- Três cartões de indicadores (KPIs).
- Três gráficos analíticos.
- Dados consolidados da camada Gold.

A visualização permite comparar os indicadores climáticos dos cinco municípios no período estudado.

## 8. Justificativa das principais escolhas

A arquitetura Medallion foi escolhida para separar as etapas de ingestão, tratamento e análise.

O formato Delta foi adotado para oferecer suporte às operações de escrita e atualização das tabelas.

O Unity Catalog foi utilizado para centralizar a organização dos dados.

O MERGE foi adotado para permitir atualizações incrementais na camada Silver.

O Databricks Jobs foi escolhido para automatizar a execução das etapas do pipeline.

O GitHub foi utilizado para versionar e documentar o desenvolvimento, facilitando a manutenção e a apresentação do projeto.

## 9. Considerações finais

As decisões técnicas adotadas permitiram construir um pipeline organizado, com separação de responsabilidades, validação dos dados, processamento automatizado e disponibilização de indicadores para análise.

O projeto demonstra a aplicação prática de conceitos de Engenharia de Dados utilizando o ecossistema Databricks.