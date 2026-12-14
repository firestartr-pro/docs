# State Repo Apps

This feature enables GitOps-based deployment workflows for application state repositories.

An application state repository (state repo, generally named `app-<name>`) is a Git repository that holds the Kubernetes deployment configurations for an application, or infrastructure, and secrets related to a specific application or set of services that compose it.

It provides automated CI/CD pipelines for managing Kubernetes workloads, Terraform workspaces, and secrets through GitHub Actions and ArgoCD.

## Overview

The `state_repo_apps` feature installs GitHub Actions workflows that manage an application state repository, enabling three types of deployments:

1. **Kubernetes Workloads** - Deploy containerized applications
2. **Terraform Workspaces** - Manage infrastructure as code with TFWorkspace claims
3. **Secrets Management** - Deploy and sync secrets using External Secrets Operator

All deployments follow a [GitOps pattern](https://www.gitops.tech/#pull-based-deployments) where:
- changes are validated through pull requests to the repository default branch
- After merge, the deployment manifests (CRs) are rendered (*hydrated*) into new pull requests to the `deployment` branch, one for every affected deployment coordinates.
- **ArgoCD** is in charge of monitoring the `deployment` branch and **pull** the changes from the repository to the destination cluster.
![gitops schema](images/gitops-pull.png)

This feature follows [the `pull` model](https://www.gitops.tech/#pull-based-deployments), where the changes are hydrated and committed to the `deployment` branch and then ArgoCD detects those changes and applies them to the cluster, as opposed to [the `push` model](https://www.gitops.tech/#push-based-deployments), where the changes are pushed to the cluster directly after being rendered.

## Repository Structure

The repository is structured with 2 head branches:
- the default branch (usually `master` or `main`), where users upload their deployment configurations.
- the `deployment` branch, where the CRs to be deployed are hydrated by the `generate-deployment-<type>.yaml`.

Each branch is structured as follows:

### Default branch (`main`)

Upon installation, three main directories are created: `kubernetes`, `tfworkspaces`, and `secrets`.

Each directory holds the dehydrated deployment files for its type and follows the expected folder structure described below:
- `kubernetes` folder structure: `<platform>`/`<tenant>`/`<environment>`. At the same level as the `environment` folder, an `<environment_name>.yaml` file is expected, which contains the [Helmfile release configuration](KUBERNETES_README/#helmfile-configuration) for rendering the Helm charts.
- `tfworkspaces` folder structure: `<platform>`/`<tenant>`/`<environment>`. This folder can contain multiple different, unrelated `TFWorkspaceClaim`s.
- `secrets`: the expected structure is: `<tenant>`/`<environment>`. This folder can contain multiple `SecretsClaim`s.

> [!NOTE]
> Note that the deployment coordinates are defined by the folder structure, and must match the configuration in the `.firestartr` repository.

### Deployment branch (`deployment`)

This branch contains the hydrated deployments generated from the default branch config files. These files are Custom Kubernetes Resources (CRs) that will be deployed to the cluster and managed by its corresponding controllers.

The folder structure is similar to the default branch, as the same `kubernetes`, `tfworkspaces`, and `secrets` folders are created in both branches, with one exception: the `tfworkspaces` folder has no additional sub-folders, and all rendered `TFWorkspaceClaim`'s are placed directly inside it.

This branch shouldn't be edited manually unless necessary; however, all changes should be done via PRs to the default branch.

## Workflows Provided

### Validation
- **Validate PR** (`validate-pr.yml`) - Validates all pull request changes before merging

### Manual Deployments
- **Generate Kubernetes Deployment** (`generate-deployment-kubernetes.yml`):  Manually deploy Kubernetes workloads
- **Generate TFWorkspace Deployment** (`generate-deployment-tfworkspaces.yml`): Manually deploy Terraform workspaces
- **Generate Secrets Deployment** (`generate-deployment-secrets.yml`): Manually deploy secrets

### Automatic Deployments
- **Auto-generate Deployments** (`auto-generate-deployments.yml`): Automatically create deployments pull-requests when changes are merged to the main branch, for all deployments affected by the changes. It also previews pull requests labeled with `hydrate-pr`.

#### Preview Hydration on Pull Requests

Pre-merge branches can hydrate their changed deployments without going through the Actions tab manually:

1. Open a pull request targeting the default branch that changes files under `kubernetes/`, `secrets/`, or `tfworkspaces/`.
2. Add the **`hydrate-pr`** label.
3. Wait for the **Auto-generate deployments** workflow to dispatch the relevant deployment generators.

The label behaves as a persistent opt-in while the pull request is open:

- Adding the label hydrates the coordinates changed by the pull request.
- Every new push re-hydrates them.
- Reopening the pull request re-hydrates them.
- Removing the label stops future automatic previews.

Preview hydration uses the pull request head ref as the values source, but runs the workflow definitions from the default branch. The dispatcher uses `pull_request_target`, so changes to workflow files on the PR branch are never executed. Only pull requests from branches in the same repository are eligible; forks are ignored because they cannot access the required GitHub App secrets.

> [!IMPORTANT]
> Preview hydration PRs always ignore the `AUTO_MERGE` control file. They must be reviewed and merged explicitly, even when the deployment directory contains an `AUTO_MERGE` file.

Generated deployment pull requests originating from a preview are titled with a `[PR #N]` prefix so they can be traced back to the source pull request.

> [!NOTE]
> Preview and post-merge hydration share the same deployment pull-request branches. Hydrating the same coordinate again replaces the previous deployment pull request for that coordinate; the most recent hydration wins. All deployment writers, including image-update dispatches, use a concurrency group per writer family so a branch cannot be replaced between pull-request creation and auto-merge. A single image dispatch can contain several coordinates, so the group covers the whole Kubernetes or TFWorkspaces family rather than just the first image. `queue: max` keeps pending image updates in order (up to 100) instead of letting a later update replace an earlier one. Unrelated coordinates in the same family run one at a time.

### Delete Deployments
- **Delete Kubernetes Deployment** (`delete-deployment-kubernetes.yml`) - Create deletion PR for Kubernetes workloads
- **Delete TFWorkspace Deployment** (`delete-deployment-tfworkspaces.yml`) - Create deletion PR for Terraform workspaces
- **Delete Secrets Deployment** (`delete-deployment-secrets.yml`) - Create deletion PR for deployed secrets

### Auto-Update Workflows
- **Dispatch Image to Kubernetes** (`dispatch-image-kubernetes.yml`) - Auto-update Kubernetes workloads when new images are pushed
- **Dispatch Image to TFWorkspaces** (`dispatch-image-tfworkspaces.yml`) - Auto-update TFWorkspace images

## Documentation

For detailed information on each deployment type:

- **[Kubernetes Deployments](KUBERNETES_README/)** - Complete guide for deploying containerized applications
- **[TFWorkspace Deployments](TFWORKSPACES_README/)** - Guide for managing Terraform infrastructure
- **[Secrets Management](SECRETS_README/)** - How to deploy and manage secrets

## Key Features

- GitOps-based deployment using ArgoCD
- Automated image updates with optional auto-merge
- Support for multiple helm chart registries (OCI, HTTPS)
- OIDC authentication for cloud providers (Azure, AWS)
- Pull request validation and preview
- Customizable rendering configurations

## Quick Start

1. **Configure your workload** - Add configuration files to `kubernetes/`, `tfworkspaces/`, or `secrets/` directories, following the expected structure seen above.
2. **Create a pull request** to the default branch - The PR will be validated automatically.
3. **Preview optionally** - Add the `hydrate-pr` label to hydrate the modified coordinates from the PR branch before merging.
4. **Merge to main** - Once approved, merge your changes. Post-merge hydration then refreshes the deployment manifests.
5. **Review the deployment PR** - Merge the generated PR against the `deployment` branch, or let `AUTO_MERGE` do it for post-merge hydration.
6. **Monitor ArgoCD** - ArgoCD will detect changes in the `deployment` branch and apply them to the cluster.

Additionally, within your organization, a `.firestartr` repository should exist (if it doesn't, contact platform team). This repository contains various configuration files that need to be set up for the deployment process to work correctly. You can read more about it in the [Firestartr documentation](https://docs.firestartr.dev/docs/The-dot-firestartr-repository/).

## Auto-Update Setup
Every time a new image is pushed to a container registry, an event can be sent to this repository to trigger an automatic update of the deployments using that image.

This is done through the `dispatch-image-<type>.yaml` workflows, which listen for repository dispatch events with the appropriate payload.

> [!NOTE]
> The payload is triggered normally from the service code repository, using the [Firestartr's Build and Dispatch Docker Images](https://docs.firestartr.dev/docs/features/build_and_dispatch_docker_images/) feature.

### Auto-Merge Deployment PRs
This feature can be optionally combined with automatic merging of the generated deployment pull-requests, by adding an empty **`AUTO_MERGE`** file to the deployment directory (e.g., `kubernetes/my-platform/my-tenant/my-environment/AUTO_MERGE`), in the **repository default branch**.

`AUTO_MERGE` only applies to post-merge hydration. Deployment pull requests generated from a `hydrate-pr` preview are never auto-merged.

## Configuration

The workflows support customization through configuration files in `.github/`:

- `hydrate_k8s_config.yaml` - Config file for Kubernetes deployments. Allows configuring the helmfile image version and additional commands for the container, before executing the helmfile rendering process.
- `hydrate_tfworkspaces_config.yaml` - Config file for TFWorkspace deployments. Allows configuring the firestartr image version and additional commands for the container, before executing the rendering process.

See the individual documentation files for complete configuration details and GitHub variables/secrets required.


### The .firestartr Repository
Additionally, within your GitHub organization, a `.firestartr` repository should exist (if it doesn't, contact platform team).

This repository, managed by the Platform team, contains various configuration guardrails files that need to be set up for the deployment process to work correctly. You can read more about it in [The dot-firestartr repository](https://docs.firestartr.dev/docs/The-dot-firestartr-repository/), but we will provide a small overview of the relevant configurations for this feature here:

- The **platforms** folder: contains the configuration for each `platform` inside the `kubernetes` and `tfworkspaces` deployments. Namely, it contains what `tenant`s and `environment`s are valid for each `platform`, and will be used to validate the subfolders inside the `kubernetes` and `tfworkspaces` folders. You can read the full documentation [here](https://docs.firestartr.dev/docs/The-dot-firestartr-repository/#-platform-configuration-example-and-field-description).
- The **validations** folder: contains the configuration files used to validate the claims inside the `tfworkspaces` folder. Read more [here](https://docs.firestartr.dev/docs/The-dot-firestartr-repository/#-app-validation-configuration-example-and-field-description).
- The **docker_registries** folder: will be checked to create the Helm repository information for the Kubernetes deployments, if not already present in the `environment.yaml` file. Read more [here](https://docs.firestartr.dev/docs/The-dot-firestartr-repository/#-registry-configuration-example-and-field-description).

## Rollback

This feature doesn't offer a specific workflow or action to perform rollbacks. Instead, the expected way to rollback a deployment is any of the following:

> [!CAUTION]
> Note that for all options the changes only affect the state repo. Further dispatches done from the code repo after a rollback will create pull-requests where the deployments will be updated as normal.

### Option 1: using GitHub to revert a PR (recommended)

Locate the deployment PR you need to rollback using GitHub's interface, and revert it by pressing the `Revert PR` button. This will create a new PR reverting the deployment PR's changes. Review this new PR and merge it as usual. This is the quickest and easiest way to rollback changes whenever available.

![revert pr](images/revert.png)

### Option 2: manually edit the deployment branch (not recommended)

- Pull the changes from the state repo (`git fetch origin`),
- checkout to the `deployment` branch and manually edit the deployment files.
- Create a PR with your changes and merge it.

This method allows for more flexibility and partial rollbacks, but is more error-prone and not recommended unless you really know what you are doing.
