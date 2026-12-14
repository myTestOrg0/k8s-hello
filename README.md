Deploying into a new kubernetes cluster
===============

1. Update `strategy.matrix.env` and `strategy.matrix.registry` in `.github/workflows/ci_alpha.yaml`
2. Update `strategy.matrix.env` in `.github/workflows/ci_beta.yaml`
3. Create values file `values-k8s-<env>.yaml` in `helm-chart` and update registry and ingress hosts.

## PR previews

Open **Actions → Preview stands management → Run workflow**, select `main`
in the branch dropdown, and enter the PR number and target environment (`dev` or `staging`).
Choose **deploy** to build an open PR or **delete** to remove its descriptor.
Delete also accepts a closed PR after its feature branch has been deleted.
The team charts repository's cleanup workflow removes descriptors older than
72 hours when its schedule is enabled on the default branch. Use manual delete
to remove a preview sooner.

The reusable workflow looks up the PR by number and verifies that its head
belongs to this repository. Deploy builds the exact PR head commit,
pushes `k8s-hello:pr-<number>` to Harbor, and commits
`previews/<environment>/k8s-hello-pr-<number>.yaml` to the team charts branch.
The descriptor records the image digest, source commit SHA and UTC `updated`
timestamp in `YYYYMMDDHHMM` format. Delete removes that descriptor from the
charts branch and skips image publishing. The workflow summary shows
the result and links to the charts commit when one was made. The workflow also
comments on the PR with the preview hostname after deploy or confirms deletion.

### What the workflow checks

- Manual requests target one environment, either `dev` or `staging`.
- GitHub allows only `main` to use the `preview` environment for image publishing
  and descriptor updates. A deploy dispatched from another branch can still
  validate and build without those credentials.
- The PR number resolves to a same-repository head commit. Deploy requires an
  open PR, and an optional branch supplied by an older caller must match its head.
- The app name and charts repository and branch have valid formats. For deploy,
  the workflow also checks the Harbor image reference, Helm override syntax,
  and that aliases produce distinct preview resource names.
- Before pushing the image and again before committing the descriptor, the
  workflow checks that the PR is still open at the same commit.

### Repository setup

1. Publish `k8s-preview.yml` to `myTestOrg0/actions`. Set `main` as the app
   repository's default branch, protect it, and merge `.github/workflows/preview.yaml` there.
   Enable the reusable workflow in the app's Actions policy if it uses an
   allowlist.
2. Set the app repository's Actions variable `REGISTRY_USERNAME` to the staging
   Harbor robot account. Set `PREVIEW_STAGING_REGISTRY_URL` or `REGISTRY_URL` to
   the staging Harbor hostname. The reusable workflow sets the IaaC dev registry
   and robot username.
3. Create one GitHub Actions environment named `preview`. Set **Deployment
   branches and tags** to **Selected branches and tags** and add a single
   **Branch** rule for `main`. Add the Harbor robot tokens as environment
   secrets `HARBOR_IAAC_DEV_TOKEN` and `HARBOR_STAGE_TOKEN`. Keep both tokens at
   environment scope. The reusable workflow's `target` input selects the
   matching token.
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
