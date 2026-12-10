# infodengue-lakehouse

Pipeline Lakehouse no Databricks Free Edition que consome a API InfoDengue e chega até a camada Gold, com análise de dengue em Rio de Janeiro e Curitiba (2023 e 2024).

## Arquitetura

Landing (JSON) -> Bronze -> Silver -> Gold -> Gráficos

| Camada | Objeto | Descrição |
|---|---|---|
| Landing | `saude_publica.bronze.landing` | Volume com 4 JSON da API (2 cidades x 2 anos, 52 registros cada) |
| Bronze | `saude_publica.bronze.alertcity` | Dados brutos em Delta, com metadados de ingestão (208 linhas) |
| Silver | `saude_publica.silver.alertcity_semanal` | Dados tratados por semana epidemiológica |
| Gold | `saude_publica.gold.resumo_anual_cidade` | Resumo anual por cidade |
| Gold | `saude_publica.gold.serie_semanal` | Série semanal por cidade |

## Notebooks

1. `00_setup`: cria catálogo, schemas e volume
2. `01_ingestao_landing`: baixa os dados da API InfoDengue
3. `02_bronze`: grava a tabela Bronze
4. `03_silver`: limpa e organiza os dados
5. `04_gold`: gera as tabelas analíticas
6. `05-graficos`: gera os gráficos de `docs`

## Gráficos

![Casos estimados semanais](docs/casos_estimados_semanal.png.png)
![Incidência por 100 mil habitantes](docs/incidencia_100k.png.png)
![Rt semanal](docs/rt_semanal.png.png)
![Total de casos por ano](docs/total_casos_anual.png.png)

## Como reproduzir

1. Crie uma conta no Databricks Free Edition.
2. Importe o repositório como Git folder.
3. Rode os notebooks em ordem, de `00_setup` a `05-graficos`, em compute Serverless.

## Tecnologias

Databricks Free Edition, Unity Catalog, Delta Lake, PySpark, API InfoDengue.

## Resultados

- O Rio de Janeiro teve um pico de dengue no início de 2024, com cerca de 16 mil casos estimados em uma semana, muito acima de 2023.
- Curitiba teve um pico menor e mais tardio em 2024, entre março e maio, com cerca de 3 mil casos estimados por semana.
