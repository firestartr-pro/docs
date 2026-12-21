# State GitHub

## Overview

This feature provides the initial setup for the GitHub state repository, which stores the rendered Custom Resources for GitHub-related claims such as repositories, teams, memberships, and organization webhooks.

The `state_github` feature provides the initial setup for the GitHub state repository (generally named `state-github`).

This repository stores the rendered Custom Resources (CRs) for GitHub-related claims such as `ComponentClaim` (repositories), `GroupClaim` (teams), `UserClaim` (memberships), and `OrgWebhookClaim` (organization webhooks). The CRs in this repository are generated (*hydrated*) by the claims repository workflows and managed through pull requests.

## Repository Structure

- **`.config/`** - Configuration directory containing:
  - **`resources/`** - Default values for GitHub resource claims (`defaults_github_group.yaml`, `defaults_github_membership.yaml`, `defaults_github_repository.yaml`, `defaults_github_orgruleset.yaml`).
  - **`branch_strategies.yaml`** - Branch protection strategies configuration.
  - **`expander_branch_strategies.yaml`** - Expander branch strategies for component claims.
- **Root directory** - Contains the rendered CR files (`.yaml`) generated from the claims repository.

## Provider config names and upgrades

The `defaults_*.yaml` files set `context.provider` and `context.backend` to
`github-<org>` and `tfstate-<org>`, where `<org>` is the claim's GitHub
organization. Those `FirestartrProviderConfig` resources must exist with
exactly those names; if your customer name differs from the organization, edit
the files after installing.

> [!WARNING]
> All files under `.config/` are **user managed**: they are written when the
> feature is first installed and never updated afterwards. Upgrading the
> feature does not change them in an existing `state-github` repository.
>
> When a new version supports a new claim kind (for example
> `defaults_github_orgruleset.yaml` for `OrgRulesetClaim`), add its defaults
> file to `.config/resources/` by hand, copying it from this feature's
> templates and setting the provider config names your organization uses.

## Workflows Provided

- **Auto-merge** (`auto-merge.yaml`) - Automatically merges hydration pull requests when the `AUTO_MERGE` control file is present.

## Auto-Merge Hydration PRs

Hydration pull-requests created by the claims repository workflows can be automatically merged by adding an empty **`AUTO_MERGE`** file to the **root** of this repository, in the **default branch**.

### How to enable

Create an empty `AUTO_MERGE` file at the root of the repository:

```bash
touch AUTO_MERGE
git add AUTO_MERGE
git commit -m "Enable auto-merge for hydration PRs"
git push
```

### How it works

- When the `AUTO_MERGE` file is present, any hydration PR (branches starting with `automated/`) will be automatically merged.
- If the file is removed, hydration PRs will require manual review and merge.
