# UC Model Migration — Single-Environment Pipeline

Migrate MLflow registered models from one Unity Catalog catalog to another on the **same metastore**. Source models are never modified or deleted. Model names are preserved. Works on both serverless and classic compute.

## 4 Workflows, 2 Bundles

| Workflow | Bundle | Deploy to | Run command |
|---|---|---|---|
| **src_model_migration_cleanup** | `source/` | Source workspace | `cd source && databricks bundle run src_model_migration_cleanup` |
| **src_model_export** | `source/` | Source workspace | `cd source && databricks bundle run src_model_export` |
| **tgt_model_migration_cleanup** | `target/` | Target workspace | `cd target && databricks bundle run tgt_model_migration_cleanup` |
| **tgt_model_migration_register** | `target/` | Target workspace | `cd target && databricks bundle run tgt_model_migration_register` |

## Quick Start

```bash
# 1. Authenticate to both workspaces
databricks auth login -p <src-profile> --host <source-workspace-url>
databricks auth login -p <tgt-profile> --host <target-workspace-url>

# 2. Set variables in source/databricks.yml and target/databricks.yml

# 3. Deploy both bundles
cd source && databricks bundle validate && databricks bundle deploy
cd ../target && databricks bundle validate && databricks bundle deploy

# 4. Run in order
cd ../source && databricks bundle run src_model_migration_cleanup
cd ../source && databricks bundle run src_model_export
cd ../target && databricks bundle run tgt_model_migration_cleanup
cd ../target && databricks bundle run tgt_model_migration_register
```

## Variables

Set in each bundle's `databricks.yml`:

| Variable | Description |
|---|---|
| `source_catalog` | Source UC catalog |
| `target_catalog` | Target UC catalog |
| `schema` | Schema name |
| `model_names` | Comma-separated model short names |
| `export_volume` | Export volume name |
| `import_volume` | Import volume name (target bundle only) |

## Prerequisites

- Databricks CLI (v0.278.0+); auth via OAuth or Azure CLI.
- Source and target catalogs on the **same Unity Catalog metastore**.
- Permissions: read models in source; create/use target catalog, schema, volume; run jobs.

See **SETUP.md** for compute options, customization, and known limitations. See **REQUIREMENTS.md** for full design.
