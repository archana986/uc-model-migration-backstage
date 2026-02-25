# UC Model Migration — Backstage Template

A [Backstage Software Template](https://backstage.io/docs/features/software-templates/) that scaffolds a fully configured Databricks Asset Bundle project for migrating MLflow registered models between Unity Catalog catalogs on the **same metastore**.

## What this template does

When a developer fills in the Backstage form and submits, this template generates a ready-to-deploy project containing:

- **Two Databricks Asset Bundles** (`source/` and `target/`), each deployed to its own workspace
- **4 workflows** (Databricks jobs) with all parameters pre-configured from the form inputs
- **8 notebooks** that perform the migration end to end using the MLflow Python SDK
- **Documentation** (README, SETUP, REQUIREMENTS) embedded in the generated project

Source registered models are **never modified or deleted**. Model names are preserved in the target catalog with no suffixes.

## How the migration works

The pipeline uses a **volume-based re-log approach** via the MLflow Python SDK:

1. **Export** — Reads model versions, artifacts, metrics, params, tags, aliases, and signatures from the source catalog and writes them to a UC Volume
2. **Transfer** — Copies the export volume contents to the target import volume (cross-catalog, same metastore)
3. **Import & Register** — Loads each model artifact from the volume, re-logs it with all metadata into a new MLflow run, and registers it in the target catalog
4. **Validate & Reconcile** — Verifies all versions were registered correctly and produces a reconciliation report

```mermaid
flowchart LR
    subgraph SourceWorkspace["Source Workspace"]
        direction TB
        SC["Source Catalog\n(read-only)"]
        EV["Export Volume\n/Volumes/.../model_exports/"]
        S1["1. Cleanup Export\n(optional)"]
        S2["2. Export Models"]
        S1 --> S2
        SC -.->|"read versions,\nartifacts, metadata"| S2
        S2 -->|"write"| EV
    end

    subgraph TargetWorkspace["Target Workspace"]
        direction TB
        IV["Import Volume\n/Volumes/.../model_imports/"]
        TC["Target Catalog\n(write)"]
        T1["3. Cleanup Target\n(optional, for reruns)"]
        T2["4a. Transfer"]
        T3["4b. Import & Register"]
        T4["4c. Validate"]
        T5["4d. Reconciliation\nReport"]
        T1 --> T2
        T2 -->|"write"| IV
        IV -.->|"read"| T3
        T3 -->|"register models"| TC
        T3 --> T4
        T4 --> T5
    end

    EV -->|"volume copy\nacross catalogs"| T2
```

## Where artifacts are placed

| Artifact | Location | Purpose |
|---|---|---|
| Exported model files | `/Volumes/<source_catalog>/<schema>/<export_volume>/` | Versioned artifacts, metadata JSON, manifest |
| Imported model files | `/Volumes/<target_catalog>/<schema>/<import_volume>/` | Copy of export used for registration |
| Registered models | `<target_catalog>.<schema>.<model_name>` | UC registered models in the target catalog |
| Migration experiments | `/Users/<user>/migration_<model_name>` | MLflow experiments in the target workspace |
| Reconciliation report | Job run output (notebook cell results) | Version counts and alias comparison |

## Two ways to use this project

### Option A: With Backstage (self-service scaffolding)

Register this template in your Backstage instance and developers scaffold customized projects through a form. See [BACKSTAGE_SETUP.md](BACKSTAGE_SETUP.md) for registration instructions.

### Option B: Without Backstage (direct DAB deployment)

Use the files in `skeleton/` directly as a Databricks Asset Bundle project:

1. Copy `skeleton/` contents to a new folder
2. Edit `source/databricks.yml` and `target/databricks.yml` with your catalog, schema, model names, and workspace details
3. Deploy with the Databricks CLI or via the Databricks workspace UI (Git Folders)

## Template form fields

The Backstage form collects all configuration needed for a working deployment:

| Field | Description |
|---|---|
| Source / Target Catalog | UC catalog names (must share a metastore) |
| Schema | Schema containing the models |
| Model Names | Comma-separated list of model short names |
| Export / Import Volume | Volume names for artifact staging |
| Source / Target Host | Databricks workspace URLs |
| Source / Target CLI Profile | Databricks CLI profile names (for local CLI deploy only) |
| Compute Type | Serverless (default) or classic cluster |
| Cloud Provider | Azure, AWS, or GCP (affects node type defaults) |
| Spark Version | DBR version for classic clusters (default: 17.3.x-scala2.12) |
| Node Type ID | Instance type for classic clusters |
| Permissions Group | Workspace group granted CAN_VIEW on jobs |
| Bundle Name Prefix | Prefix for the two bundle names |

## Repository structure

```
model-migration-backstage/
├── README.md                          # This file — template overview
├── BACKSTAGE_SETUP.md                 # How to register in Backstage
├── template.yaml                      # Backstage template definition (form + steps)
├── catalog-info.yaml                  # Backstage catalog entry
│
└── skeleton/                          # Templatized project skeleton
    ├── .gitignore
    ├── README.md                      # Generated project documentation
    ├── SETUP.md                       # Deploy, run, and customize instructions
    ├── REQUIREMENTS.md                # Full technical design specification
    │
    ├── source/                        # Source bundle (deploy to source workspace)
    │   ├── databricks.yml             # Bundle config with DAB variables
    │   ├── resources/
    │   │   ├── src_cleanup_job.yml    # Job: clear export volume (optional)
    │   │   └── src_migration_job.yml  # Job: export models to volume
    │   └── src/
    │       └── notebooks/
    │           ├── 02_cleanup_export.ipynb   # Wipe export volume contents
    │           └── 03_export.ipynb           # Read models → write to volume
    │
    └── target/                        # Target bundle (deploy to target workspace)
        ├── databricks.yml             # Bundle config with DAB variables
        ├── resources/
        │   ├── tgt_cleanup_job.yml    # Job: clear target volume + models (optional)
        │   └── tgt_migration_job.yml  # Job: transfer → import → validate → reconcile
        └── src/
            └── notebooks/
                ├── 04_transfer.ipynb              # Copy from source volume → target volume
                ├── 05_import.ipynb                # Re-log & register models in target catalog
                ├── 06_validate.ipynb              # Verify all versions registered correctly
                ├── 07_cleanup_target_volume.ipynb  # Wipe target import volume contents
                ├── 08_cleanup_target_models.ipynb   # Delete target models + versions + aliases
                └── 09_reconciliation.ipynb         # Compare source vs target, produce report
```

## Prerequisites

- Source and target catalogs on the **same Unity Catalog metastore**
- Permissions: read models in source; create/manage target catalog, schema, volume; run jobs
- For CLI deploy: Databricks CLI v0.278.0+, OAuth or Azure CLI auth
- For workspace UI deploy: Serverless compute enabled, Git Folders configured
- For Backstage: A running Backstage instance with GitHub integration
