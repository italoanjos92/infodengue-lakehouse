
# InfoDengue Lakehouse

Pipeline Lakehouse desenvolvido no Databricks Free Edition, consumindo dados da API InfoDengue e realizando o processamento até a camada Gold, com análise epidemiológica da dengue em Rio de Janeiro e Curitiba, nos anos de 2023 e 2024.

## Arquitetura

Landing (JSON) → Bronze → Silver → Gold → Gráficos

| Camada | Objeto | Descrição |
|---|---|---|
| Landing | `saude_publica.bronze.landing` | Volume com os JSON da API (2 cidades x 2 anos, 52 registros por extração) |
| Bronze | `saude_publica.bronze.alertcity` | Dados brutos em Delta, com metadados de ingestão (416 linhas, incluindo extrações repetidas) |
| Silver | `saude_publica.silver.alertcity_semanal` | Dados tratados, uma linha por município e semana epidemiológica (208 linhas) |
| Gold | `saude_publica.gold.resumo_anual_cidade` | Resumo anual por cidade (4 linhas) |
| Gold | `saude_publica.gold.serie_semanal` | Série semanal por cidade (208 linhas) |

## Decisões técnicas da Silver

- **Grão:** uma linha por município e semana epidemiológica.
- **Chave:** `geocode` + SE.
- **Versão:** `_data_ingestao`, com o nome do arquivo como critério de desempate.
- **Escopo:** a Landing possui duas extrações de cada fatia. A Bronze preserva todos os registros (416 linhas), enquanto a Silver mantém uma linha por chave, considerando a extração mais recente (208 linhas).
- **Carga idempotente:** a Silver utiliza `MERGE`. A primeira carga insere 208 linhas e uma segunda execução não gera novas alterações.

## Data Quality

Foram implementadas quatro regras de qualidade, todas com zero violações na carga atual.

| Regra | Violações | Ação |
|---|---:|---|
| Chave nula | 0 | Interrompe o notebook (`assert`) |
| Chave duplicada | 0 | Interrompe o notebook (`assert`) |
| `casos_est` negativo | 0 | Conta e mantém a linha na Silver |
| Data de início da semana no futuro | 0 | Conta e mantém a linha na Silver |

## Gold

Foram desenvolvidas duas tabelas analíticas:

**`resumo_anual_cidade`**

Apresenta:
- Casos notificados e estimados.
- Incidência máxima e média por 100 mil habitantes.
- Rt médio.
- Semanas em nível alto.
- Semana do pico epidemiológico.
- População.

**`serie_semanal`**

Apresenta a série epidemiológica semanal por município, preservando as 208 linhas da Silver.

As duas tabelas possuem comentários (`COMMENT`) no catálogo. O notebook valida o resumo com quatro linhas (duas cidades x dois anos) e a série semanal com a mesma quantidade de registros da Silver.

## Orquestração

O Job `infodengue-pipeline` realiza a execução automatizada do pipeline, encadeando cinco tarefas em compute Serverless:

`ingestao_landing` → `bronze` → `silver` → `gold` → `graficos`

A definição da orquestração está no arquivo `databricks.yml`.

As cinco tarefas foram executadas com sucesso nas execuções realizadas.

### Evidência de execução do Job

A imagem abaixo demonstra a execução do pipeline no Databricks Jobs, com as cinco tarefas concluídas com sucesso.

![Execução do Job InfoDengue](docs/jobs.jpg)

## Notebooks

| Notebook | Responsabilidade |
|---|---|
| `00_setup` | Criação do catálogo, schemas e volume |
| `01_ingestao_landing` | Consumo da API InfoDengue e ingestão dos dados |
| `02_bronze` | Gravação dos dados brutos em Delta |
| `03_silver` | Tratamento, contrato de dados, MERGE e Data Quality |
| `04_gold` | Construção das tabelas analíticas |
| `05-graficos` | Geração dos gráficos salvos na pasta `docs` |

## Perguntas de negócio

**1. Qual cidade teve o maior impacto em 2024?**

O Rio de Janeiro apresentou o maior volume, com 141.854 casos estimados no ano e pico de 16.339 casos na semana epidemiológica 8. Sua incidência máxima foi de 246,59 por 100 mil habitantes. Curitiba somou 48.289 casos, com pico de 3.415 na semana 19.

**2. O aumento de 2023 para 2024 foi igual nas duas cidades?**

Não. O Rio de Janeiro passou de 45.722 para 141.854 casos, aproximadamente 3,1 vezes. Curitiba passou de 3.073 para 48.289 casos, aproximadamente 15,7 vezes, partindo de um nível bem mais baixo.

**3. Qual cidade teve a maior pressão média sobre a população?**

Em 2024, Curitiba apresentou maior incidência média semanal, de 49,61 por 100 mil habitantes, contra 41,17 no Rio de Janeiro, apesar de registrar menos casos em números absolutos.

**4. Por quanto tempo a transmissão ficou em nível alto?**

Curitiba permaneceu 51 semanas em nível alto em 2024, contra 24 semanas no Rio de Janeiro. Os dados mostram uma epidemia mais prolongada em Curitiba e mais concentrada no Rio.

**5. Quando ocorreram os picos?**

O Rio de Janeiro apresentou seu pico na semana epidemiológica 8 de 2024 e na semana 18 de 2023. Curitiba apresentou o pico na semana 19 nos dois anos, em maio.

**6. O Rt médio indicou crescimento da transmissão?**

O Rt médio ficou acima de 1 no Rio de Janeiro em 2023 (1,113), em Curitiba em 2023 (1,092) e em Curitiba em 2024 (1,184), indicando potencial de crescimento da transmissão na média dos respectivos períodos. No Rio de Janeiro em 2024, o indicador ficou em 0,993, próximo de 1.

## Resultados

- O Rio de Janeiro teve o pico de dengue em 2024, na semana epidemiológica 8, com 16.339 casos estimados, muito acima de 2023 (pico de 1.919 casos na semana 18).
- Curitiba teve um pico menor e mais tardio em 2024, na semana 19, com 3.415 casos estimados. A incidência média anual foi de 49,61 por 100 mil, contra 3,15 em 2023.

## Gráficos

### Casos estimados semanais

![Casos estimados semanais](docs/casos_estimados_semanal.png.png)

### Incidência por 100 mil habitantes

![Incidência por 100 mil habitantes](docs/incidencia_100k.png.png)

### Rt semanal

![Rt semanal](docs/rt_semanal.png.png)

### Total de casos por ano

![Total de casos por ano](docs/total_casos_anual.png.png)

## Como reproduzir

1. Crie uma conta no Databricks Free Edition.
2. Importe o repositório como Git Folder.
3. Execute o notebook `00_setup` uma vez.
4. Execute o Job `infodengue-pipeline` ou rode os notebooks de `01_ingestao_landing` até `05-graficos`, em ordem, utilizando compute Serverless.

## Tecnologias utilizadas

- Databricks Free Edition
- Unity Catalog
- Delta Lake
- PySpark
- Python
- API InfoDengue
- GitHub

## Limitações e próximos passos

- A análise contempla dois municípios e dois anos (2023 e 2024).
- A expansão para outros municípios e períodos pode ampliar a abrangência das análises.
- Como evolução, podem ser implementados agendamento periódico do Job, monitoramento de qualidade e uma camada específica para registros rejeitados.

---

**Projeto:** InfoDengue Lakehouse  
**Objetivo:** Aplicar conceitos de Engenharia de Dados e arquitetura Lakehouse em dados públicos de saúde.
