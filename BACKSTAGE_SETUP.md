# Backstage Template Setup

Register this template in your Backstage instance so developers can scaffold UC Model Migration projects via a self-service form.

## Prerequisites

- A running [Backstage](https://backstage.io) instance
- GitHub (or GitHub Enterprise) integration configured in your Backstage `app-config.yaml`
- A GitHub Personal Access Token with `repo` scope configured under `integrations.github`

## Step 1: Fork or clone this repository

Fork this repo into your organization, or clone it into wherever your Backstage templates are stored.

## Step 2: Register in your Backstage catalog

Add the template to your `app-config.yaml` under `catalog.locations`. Use a `url` type pointing to your fork, or a `file` type if you host templates locally.

**URL-based (recommended for teams):**

```yaml
catalog:
  locations:
    - type: url
      target: https://github.com/<your-org>/model-migration-backstage/blob/main/template.yaml
      rules:
        - allow: [Template]
```

**File-based (local development):**

```yaml
catalog:
  locations:
    - type: file
      target: <path-to>/model-migration-backstage/template.yaml
      rules:
        - allow: [Template]
```

## Step 3: Configure GitHub integration

Your Backstage instance needs a GitHub integration to publish scaffolded projects. In your `app-config.yaml`:

```yaml
integrations:
  github:
    - host: github.com
      token: ${GITHUB_TOKEN}
```

For GitHub Enterprise, add your enterprise host:

```yaml
integrations:
  github:
    - host: github.yourcompany.com
      apiBaseUrl: https://github.yourcompany.com/api/v3
      token: ${GHE_TOKEN}
```

Set the `GITHUB_TOKEN` (or `GHE_TOKEN`) environment variable before starting Backstage. The token needs `repo` scope.

## Step 4: Use the template

1. Open your Backstage instance and go to the **Create** page
2. Select **"UC Model Migration — Single Environment"**
3. Fill in the form (source/target catalogs, schema, model names, workspace URLs, compute config)
4. On the Repository page, choose to create a new repo or open a PR on an existing one
5. Enter the **owner** and **repo name** separately (do not paste a full URL into the repo name field)
6. Submit -- Backstage scaffolds the project and publishes it to GitHub

## Customization

### Change form fields

Edit `template.yaml` under `spec.parameters` to add, remove, or modify form fields. Each field uses Nunjucks templating (`${{ values.field_name }}`) to inject values into the skeleton files.

### Change project code

Edit files in `skeleton/` to modify the generated project. YAML files (`.yml`) and markdown files are templated with Nunjucks. Notebook files (`.ipynb`) are copied as-is.

### Change Git provider

The template defaults to GitHub (`publish:github` / `publish:github:pull-request`). To use a different provider, replace the publish steps in `template.yaml`:

| Provider | Create repo action | PR/MR action |
|---|---|---|
| GitHub | `publish:github` | `publish:github:pull-request` |
| GitLab | `publish:gitlab` | `publish:gitlab:merge-request` |
| Bitbucket Cloud | `publish:bitbucketCloud` | `publish:bitbucketCloud:pull-request` |
| Azure DevOps | `publish:azure` | — |

Also update `allowedHosts` in the `RepoUrlPicker` to match your provider's host.

## Template structure

```
model-migration-backstage/
  template.yaml           # Backstage template definition (form + scaffolding steps)
  catalog-info.yaml       # Registers this as a template in the Backstage catalog
  BACKSTAGE_SETUP.md      # This file
  skeleton/               # Project skeleton (templated per form input)
    .gitignore
    README.md
    REQUIREMENTS.md
    SETUP.md
    source/               # Source bundle (deployed to source workspace)
      databricks.yml
      resources/
      src/notebooks/
    target/               # Target bundle (deployed to target workspace)
      databricks.yml
      resources/
      src/notebooks/
```
