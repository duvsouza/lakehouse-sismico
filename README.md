# lakehouse-sismico
Pipeline medalhão de terremotos no Databricks

## Estrutura

```
databricks.yml                     # definição do bundle (targets dev/prod, variáveis)
resources/lakehouse_sismico.job.yml  # job: bronze (usgs, emsc) -> silver -> gold
src/                               # notebooks
```

## Deploy com Databricks Asset Bundles

Pré-requisito: [Databricks CLI](https://docs.databricks.com/dev-tools/cli/install.html) v0.218+.

```bash
databricks auth login --host https://<seu-workspace>.cloud.databricks.com
databricks bundle validate              # confere a configuração
databricks bundle deploy -t dev         # sobe notebooks e cria o job "[dev <usuario>] lakehouse_sismico"
databricks bundle run lakehouse_sismico -t dev
databricks bundle run lakehouse_sismico -t dev --params ano=2024,extrair=nao
databricks bundle deploy -t prod        # produção
```
