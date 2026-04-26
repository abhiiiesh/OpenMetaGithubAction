# OpenMetadata Data Impact Analysis Action

A GitHub Action that performs "Data Impact Analysis" on Pull Requests. When a developer modifies a data asset (e.g., a SQL file, dbt model), this action queries OpenMetadata's lineage graph via the OpenMetadata AI SDK to determine downstream impact and automatically posts an impact report as a comment on the PR.

## Usage

Create a workflow file in your repository (e.g., `.github/workflows/impact-analysis.yml`):

```yaml
name: Data Impact Analysis

on:
  pull_request:
    paths:
      # Optional: filter the files that trigger the analysis
      - '**/*.sql'
      - 'dbt/models/**'
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: write # Required to post comments on PRs

jobs:
  analyze:
    name: Impact Analysis
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Required to generate accurate git diffs

      - name: Run OpenMetadata Impact Analysis
        uses: open-metadata/impact-analysis-action@v1
        with:
          ometa-host: 'https://sandbox.open-metadata.org'
          ometa-token: ${{ secrets.OMETA_TOKEN }}
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          # The github-token is optional and defaults to ${{ github.token }}
```

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `ometa-host` | Yes | Your OpenMetadata Host URL |
| `ometa-token` | Yes | Your OpenMetadata JWT Token |
| `openai-api-key` | Yes | Your OpenAI API Key for the AI Agent |
| `github-token` | No | GitHub token for posting PR comments. Defaults to `${{ github.token }}` |
| `python-files-glob` | No | Optional glob pattern to filter which files trigger analysis inside the action (e.g. "**/*.sql"). Alternatively, use GitHub Workflow `paths` filters. |

## How it works

1. It checks out the code and sets up Python 3.11.
2. It generates a `git diff` against the PR's base branch.
3. It runs the `batch_analyzer.py` script which uses the OpenMetadata AI SDK to inspect lineage and assess impact for all changed models.
4. It posts the aggregated Impact Report directly to the Pull Request. It will update the existing comment on subsequent pushes.
5. On manual `workflow_dispatch` runs, it writes the report to the GitHub Step Summary.
