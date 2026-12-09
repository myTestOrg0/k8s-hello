Deploying into a new kubernetes cluster
===============

1. Update `strategy.matrix.env` and `strategy.matrix.registry` in `.github/workflows/ci_alpha.yaml`
2. Update `strategy.matrix.env` in `.github/workflows/ci_beta.yaml`
3. Create values file `values-k8s-<env>.yaml` in `helm-chart` and update registry and ingress hosts.

## PR previews

Open **Actions → Preview stands management → Run workflow**, select your feature
branch, and enter its PR number and target environment (`dev` or `staging`).
Choose **deploy** to build an open PR or **delete** to remove its descriptor.
Delete also accepts a closed PR while its feature branch is still available.
The request dispatches **Publish preview** on `main`.
When a same-repository PR is closed or merged, **Publish preview** runs on
protected `main` and removes any descriptors for that PR in both targets.
It can do this after the feature branch has been deleted.

The reusable workflow verifies that the PR belongs to this repository and that
its head matches the selected branch. Deploy builds the exact PR commit,
pushes `k8s-hello:pr-<number>` to Harbor, and commits
`previews/<environment>/k8s-hello-pr-<number>.yaml` to the team charts branch.
The descriptor records the image digest, source commit SHA and UTC `updated`
timestamp in `YYYYMMDDHHMM` format. Delete removes that descriptor from the
charts branch and skips image publishing. The **Publish preview** summary shows
the result and links to the charts commit when one was made. The workflow also
comments on the PR with the preview hostname after deploy or confirms deletion.

### Repository setup

1. Publish `k8s-preview.yml` to `myTestOrg0/actions`. Set `main` as the app
   repository's default branch, protect it, and merge both app workflows there.
   Enable the reusable workflow in the app's Actions policy if it uses an
   allowlist.
2. Set the app repository's Actions variable `REGISTRY_USERNAME` to the robot
   account for the preview project. Set `REGISTRY_URL` for a shared Harbor
   hostname, or set `PREVIEW_DEV_REGISTRY_URL` and
   `PREVIEW_STAGING_REGISTRY_URL` to override it for each target.
3. Create one GitHub Actions environment named `preview`. Set **Deployment
   branches and tags** to **Selected branches and tags** and add a single
   **Branch** rule for `main`. Add the Harbor robot tokens as environment
   secrets `HARBOR_IAAC_DEV_TOKEN` and `HARBOR_STAGE_TOKEN`. The reusable
   workflow's `target` input selects the matching token.
4. Register a GitHub App with repository **Contents → Read and write** and
   install it on the target charts repository using **Only select repositories**.
   The App must be allowed to commit directly to the descriptor branch. If a
   ruleset blocks direct updates, scope the App's **Always allow** bypass to a
   ruleset targeting that branch.
5. In the same `preview` environment in the app repository, add
   `K8S_HELM_UPDATER_DEVOPS_APP_CLIENT_ID` as an environment variable and the
   App's PEM private key as the environment secret `K8S_HELM_UPDATER_DEVOPS_APP_PRIVATE_KEY`.
   Keep the private key at environment scope. The deploy job mints a short-lived
   installation token limited to the configured charts repository.
6. Configure the charts repository in `.github/workflows/preview.yaml`.
   The reusable workflow defaults the descriptor branch to `preview`, the
   chart revision to `main`, and the image name and chart path to `app`.
   Set an input explicitly when the app needs a different value. The descriptor
   branch must already exist and the ApplicationSets must watch their respective
   `previews/dev/*.yaml` and `previews/staging/*.yaml` paths. Set
   `name_parameter` to the chart's actual name override path.

This caller targets `myTestOrg0/helm-charts-devops` and Harbor project
`team-test` for IaaC. The charts repository branch `preview` holds
descriptors, while chart revision `ramiz_argocd_tests` supplies the chart.
Other app repositories can set their own app, image, Harbor project, and team
charts destination in the protected caller.
