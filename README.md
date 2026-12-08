Deploying into a new kubernetes cluster
===============

1. Update `strategy.matrix.env` and `strategy.matrix.registry` in `.github/workflows/ci_alpha.yaml`
2. Update `strategy.matrix.env` in `.github/workflows/ci_beta.yaml`
3. Create values file `values-k8s-<env>.yaml` in `helm-chart` and update registry and ingress hosts.

## PR preview workflow test

Push the workflow changes to your feature branch, then open **Preview
environment** in GitHub Actions and select that branch in **Run workflow**.
Enter an open PR number from this repository and select the target environment.

- `deploy` builds directly.
- `relay` exercises `run_preview.yaml` on the same branch. It starts another
  **Preview environment** run with `deploy`. Open the second run for the output.

GitHub registers manual workflow files on its default branch. The existing
`preview.yaml` entry lets you test both paths from the feature branch while
`run_preview.yaml` is absent from `main`.

The build pushes `k8s-hello:pr-<number>` to Harbor. The `describe` job uses the
exact pushed digest and prints the YAML in its step log and the run summary.
It also exposes the YAML as the `descriptor` job output.

The selected `preview-dev` or `preview-staging` environment must allow the
feature branch and have `REGISTRY_URL` and `REGISTRY_USERNAME` set as variables,
plus the `REGISTRY_TOKEN` secret. The workflow pushes to the `team-test` project.
`PREVIEW_CHART_REVISION` defaults to `main` and sets the chart revision in the
printed descriptor.
