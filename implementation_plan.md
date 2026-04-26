# Goal

Create a standalone, reusable GitHub Action that performs "Data Impact Analysis" on Pull Requests. When a developer modifies a data asset (e.g., a SQL file, dbt model), the action will query OpenMetadata's lineage graph via the AI SDK to determine downstream impact and automatically post a comment on the PR.

## User Review Required

> [!IMPORTANT]
> The original GitHub workflow we are basing this on was located inside the `ai-sdk` repository and installed the SDK locally (`pip install -e python/[langchain]`). Since this will be a standalone action, we must install the SDK from a remote source. I plan to install it directly from GitHub:
> `pip install "git+https://github.com/open-metadata/ai-sdk.git#subdirectory=python"`
> Please confirm if this is acceptable or if `openmetadata-ai-sdk` is available on PyPI.

## Open Questions

1. **GitHub Token**: The action needs to post a comment on the PR. It will require the `GITHUB_TOKEN`. Should we make this a required input, or assume the runner provides it automatically through `${{ github.token }}`?
2. **Diff Generation**: The original script generates the diff using `git diff origin/main...HEAD`. This assumes the target branch is always `main`. Since this is a reusable action, we should probably dynamically grab the base branch of the PR using `${{ github.event.pull_request.base.sha }}`. Does this sound good?

## Proposed Changes

We will create a new repository directory: `om-impact-analysis-action` (I will create this in your workspace next to `omd`).

#### [NEW] `om-impact-analysis-action/action.yml`
This file defines the composite GitHub Action. It will define the following inputs:
- `ometa-host` (Required)
- `ometa-token` (Required)
- `openai-api-key` (Required)
- `github-token` (Required, for posting the comment)

The action will contain steps to:
1. Setup Python 3.11
2. Install requirements
3. Generate the git diff between the PR branch and base branch dynamically
4. Execute the batch analyzer
5. Post the output to the PR using the `peter-evans/create-or-update-comment` action (or via github script to keep dependencies low).

#### [NEW] `om-impact-analysis-action/requirements.txt`
Dependencies to install:
```text
git+https://github.com/open-metadata/ai-sdk.git#subdirectory=python
langchain
langchain-openai
```

#### [NEW] `om-impact-analysis-action/batch_analyzer.py`
Adapted from the original script, updated to properly handle arguments and robustly parse different types of diffs if necessary.

#### [NEW] `om-impact-analysis-action/impact_analyzer.py`
The AI Agent logic utilizing the OpenMetadata AI SDK tools to inspect the lineage and impact of the modified assets.

## Verification Plan

### Manual Verification
- We will review the `action.yml` syntax to ensure it strictly conforms to composite action rules.
- We will double check that all environment variables are correctly mapped from the action inputs into the python environment.
- We will provide an example workflow snippet in a `README.md` to demonstrate how users can integrate this into their repositories.
