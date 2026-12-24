---
title: Shipping a change
parent: Infra & Ops
nav_order: 30
permalink: /infra/shipping/
---

# Shipping a change

How a change reaches production. There is one path for the three apps, and a separate one for the infrastructure in AlgoreaOps.

Merging is not production. For the frontend, the backend and the serverless app, a new Lambda version starts serving traffic when an operator **releases** a deployment in [AlgOps](https://static5.algorea.org/opsfrontend). A hotfix is a patch version that goes through the same steps.

## The path of an app change

```mermaid
flowchart TD
  Request["1. Receive a change request"] --> Develop["2. Analyze and develop on a feature branch"]
  Develop --> PullRequest["3. Open a PR and run CI"]
  PullRequest -->|"Fix issues and rerun checks"| PullRequest
  PullRequest -->|"Checks pass"| Merge["4. Review and merge to master"]
  Merge --> Version["5. Start the release skill and push a tag"]
  Version --> Build["6. Tag CI prepares the version and notifies AlgOps"]
  Build -->|"Ready"| Deploy["7. Deploy the app version for one instance"]
  Deploy -->|"New Lambda version; alias unchanged"| Release["8. Release the deployment in AlgOps"]
  Release --> Live["The instance serves the new version"]
```

Tag CI prepares the app version independently of any instance. Deploy combines it with instance settings; release selects the resulting deployment. If a backend version adds migrations, [run them separately](#migrate), before or after the release as appropriate.

Three names come from the tools and do not follow the vocabulary of this manual. The `release` skill and a GitHub release both produce a **version**, not a release. A **Lambda version** is the numbered copy of a function that AWS keeps for each deploy. A **full version** identifies one deployment: the app version plus the config and script commits.

## Develop and merge

Analyze the request and develop the change on a feature branch; the development work itself is out of scope here. Open a pull request into `master`. Fix any issues from CI or review and push updates so the checks rerun. Merge once the checks pass and the PR is approved. Never commit feature changes directly to `master`. Each repository's `AGENTS.md` lists the checks to run locally before pushing.

What CI does on a branch and after a merge:

| Repository | CI | Deployed automatically |
|:-----------|:---|:-----------------------|
| AlgoreaFrontend | CircleCI: lint, unit tests, coverage reporting, Playwright end-to-end tests, build | A preview. Every branch is published at `dev.algorea.org/branch/<branch>/`, and `master` at `dev.algorea.org`. No instance changes. |
| AlgoreaBackend | CircleCI: tests including database integration, coverage reporting to Codecov, lint, vulnerability check, and a migration test on a large dataset when the branch adds a migration | Nothing |
| AlgoreaServerless | CircleCI: unit tests, end-to-end tests, lint | Nothing |

For the backend, changed functions and branches must reach **100% coverage**. This is not a repository-wide target. See the [backend testing guide](https://github.com/France-ioi/AlgoreaBackend/blob/master/docs/architecture/testing.md#coverage-required-after-code-changes).

AlgoreaBackend also has two older GitHub Actions workflows, "Deployment" and "Apply DB migrations". They start on every push to `master` and then wait for an approval that is never given. They are not part of the path. Leave them waiting.

## Frontend translations {#frontend-translations}

The English text of the frontend is in the AlgoreaFrontend repository. Translations are in the [Crowdin project](https://crowdin.com/project/algorea) linked from that repository's [Internationalization](https://github.com/France-ioi/AlgoreaFrontend#internationalization) section. The translation files are not in git. CircleCI downloads them in the jobs `push-translation-source` and `fetch-translations`, which run on `master` and on a version tag.

On `master`, that download is followed by a build in `en`, `fr`, `de`, `it`, and `nl`, and that build is the preview at `dev.algorea.org`. The root of the preview redirects to `en/`. The other languages are `/fr/`, `/de/`, `/it/`, and `/nl/` on the same host. A feature branch is built in English only and does not call Crowdin, so a branch preview cannot show a translation.

A version tag runs the same download and builds the same five languages, then uploads them under `/frontend/releases/v<version>/`. Deploy and release use those files. They do not call Crowdin. A translation edited in Crowdin reaches an instance only inside a later version: cut it with the release skill, wait until it is `ready`, then deploy and release as usual. The skill does not tag when `master` has no commit since the last tag, so a translation-only fix needs a commit on `master` first.

An operator does not run Crowdin. New English copy is part of the frontend change. The README section above is the developer note.

A string that is still untranslated does not fail the build. It ships untranslated, so that language shows the English sentence. Before cutting a version, translate the new strings in Crowdin, and have a person review them when that is possible.

If the Crowdin jobs fail, the master preview is not updated and the tag is not uploaded, so the version does not become `ready`. A branch preview still publishes. An instance that is already released keeps the text of the version it is serving.

Which of the five languages an instance serves is `languages` in its frontend `build-config.yaml`, as [Configuration]({{ site.baseurl }}{% link algorea/infra/configuration.md %}) describes. A URL language outside that list is the 404 "No content for language" in [Diagnosis]({{ site.baseurl }}{% link algorea/infra/diagnosis.md %}#http-5xx).

The Crowdin token is in the CircleCI context `crowdin`. It is not in the repository and not in this manual.

Activity titles and descriptions are not these strings. They are content stored by the backend.

## Cut a version

Each app repository has a `release` skill for coding agents, in `.agents/skills/release/SKILL.md`. A person starts it when the merged changes are ready to version. The skill:

1. checks that the local `master` is clean and in sync with the remote;
2. reads the changes merged since the last tag and selects a version bump (typically patch for fixes or minor for new behavior);
3. prepares the changelog entry for that version; follow the app's skill for any confirmation or breaking-change decision;
4. commits the changelog, creates the tag `vX.Y.Z`, and pushes the commit and tag;
5. creates the GitHub release for the frontend and the serverless app. For the backend, tag CI creates it when the binaries are ready.

The skill file is the procedure. Follow it by hand if no agent is available.

### Tag CI prepares the version

Pushing the tag automatically starts tag CI. It prepares the app version without reading any instance's configuration:

| App | Tag CI | Deployable when |
|:----|:-------|:----------------|
| Frontend | Builds every language, uploads the files to S3 under `/frontend/releases/v<version>/` for CloudFront to serve, uploads source maps to Sentry | The upload has finished |
| Backend | Builds the binaries, publishes the GitHub release with them, publishes the API and database documentation | The GitHub release has the binaries |
| Serverless | Nothing to build. The deploy takes the source of the tag. | At once |

Tag CI reports the version status to the AlgOps backend. Wait for `ready` before deploying. For the frontend and backend, `building` means the deploy artifacts are not ready yet.

## Deploy

In AlgOps, the grid has one row per instance and one column per app.

1. Find the cell of the instance and the app.
2. Use the quick button `deploy vX.Y.Z` to deploy the latest ready version, or open **Deploy** and pick a version.
3. Wait for the new deployment to appear in the cell with the status `deployed`.

AlgOps starts an AlgoreaOps pipeline on CircleCI. The pipeline checks out the tip of `<app>_<instance>` in AlgoreaConfigs and fetches the selected app version. It prepares the Lambda package for that instance:

- **Frontend:** downloads the selected version's `index.html` for each configured language and inlines the instance's `config.js` into those HTML shells. The compiled assets stay in S3.
- **Backend:** downloads the binary from the GitHub release and builds the Lambda archives for the server and worker. The pipeline sets the Lambda environment from the backend config branch and values from AWS Parameter Store; those values are not stored in the archives.
- **Serverless:** packages the tagged source with the instance settings.

The pipeline uses the Serverless Framework to publish the Lambda version for that instance and reports `deploying`, then `deployed` or `error`, back to AlgOps. If the same full version is already deployed, it reuses that deployment.

A deploy does not move the `released` alias, so the instance keeps serving the previous version. Two things do change at deploy time, because they are not versioned with the function:

- for the frontend, the custom assets of the instance. See [Configuration]({{ site.baseurl }}{% link algorea/infra/configuration.md %}#what-a-frontend-deploy-changes-and-when);
- for the serverless app and the backend, the CloudFormation stack around the function: IAM permissions and, for the serverless app, DynamoDB tables. A version that adds a table or a permission creates it at deploy.

Several deployments can exist side by side in a cell. One of them is released.

A deploy needs the `operator` group. It does not need the danger switch.

## Release

1. In AlgOps, unlock the **Danger switch** at the top of the page. It locks itself again after five minutes.
2. In the cell, find the deployment by its full version: the app version without the leading `v`, then the short config and deploy-script commit hashes, for example `2.94.2-3fa91c2-5b2539a`. Press its release button (`R`, or **Release** in the opened deployment).
3. The deployment gets a check mark as the running version, and the one released before goes back to `deployed`.
4. Check the instance: load the site, and for the backend request `https://<host>/api/status`.

A release points the `released` alias of the function at the Lambda version of that deployment. For the backend, one release moves both the server and the worker. The switch is immediate for new requests. The frontend shell is cached for 60 seconds, so browsers follow within about a minute.

Each app and each instance is released separately. Releasing the backend for `fioi-prod` changes nothing for `tez-prod`.

The `dev` instance and the prod instances are released the same way. Nothing requires a version to be released on `dev` before a prod instance. Releasing on `dev` first is a way to check a change, and it is the operator's decision.

When a frontend version needs a newer backend, its changelog entry says so. Release the backend first.

### Rolling back {#rolling-back}

Release the previous deployment again, with the danger switch unlocked. It stays in the cell with the status `deployed` until someone deletes it. If it was deleted, deploy that version again and release it.

A rollback moves the function back. It does not undo a migration, and it does not restore custom assets of the frontend that a deploy replaced.

**Clean outdated versions** deletes the deployments that are not released, older than three days, and have at least two newer ones for the same instance and app. Keep the last known good deployment until the new release has proved itself.

## Migrate

A migration is a change of the database schema, shipped as files under `db/migrations/` in AlgoreaBackend. It is a separate action. Releasing a backend version does not migrate the database, and migrating does not release anything. A migration needs a `ready` version. It does not need that version to be deployed.

1. In AlgOps, open **DB migrations** in the backend cell of the instance.
2. Choose the backend version whose migrations must be applied.
3. Unlock the danger switch and press **Run db-migrate**.
4. Follow the job through the link **View running migration**.

The job runs on CircleCI. It downloads the backend binary and the migration files of that version, reads the admin credentials from `/alg/<instance>/Database`, and applies every migration not yet applied. **Run db-migrate-undo** reverts the last applied migration, one per run.

There is no rule on whether to migrate before or after the release. It depends on the migration: a new column that the old code ignores can be applied before the release, a removed column only after. Whatever the order, run the two close together, so that the code and the schema disagree for as short a time as possible. To know whether a version adds migrations, compare `db/migrations/` between the released tag and the new one. When an instance is several versions behind, that covers every version in between. Read the pull requests of those migrations before releasing.

How migrations are written is in [Database Migrations]({{ site.baseurl }}{% link algorea/backend/migrations.md %}).

## A config-only change

Commit to the config branch, then deploy and release the version that is already released. See [Configuration]({{ site.baseurl }}{% link algorea/infra/configuration.md %}#making-a-config-change-live).

## Changing AlgoreaOps {#changing-algoreaops}

AlgoreaOps holds three different things, and each ships differently.

**The working branch is `v3`.** GitHub shows `master` as the default branch, but `master` has no pipeline and is not deployed. Base every change on `v3`. A change counts once it is on `v3`.

| What changes | Path in the repository | How it ships |
|:-------------|:-----------------------|:-------------|
| Infrastructure | `terraform/` | Merge to `v3`, then `terraform apply` by hand |
| Deploy scripts and Lambda packaging | `scripts/`, `src/backend-sls/`, `src/frontend-sls/` | Merge to `v3`. Used by the next deploy of an app, which then gets a new full version. |
| The AlgOps dashboard | `src/AlgOpsBackend/`, `src/AlgOpsFrontend/` | Merge to `v3`. Deployed to production by the push. |

### What a push to `v3` does

Every push to `v3` starts a CircleCI workflow that deploys the AlgOps dashboard, backend and frontend, to production. There is no deploy and release step for AlgOps itself.

The same workflow still starts `search-deploy` for [legacy search]({{ site.baseurl }}{% link algorea/infra/runtime.md %}#legacy-pieces). The job does nothing when that service is unchanged.

A push to `v3` does not apply Terraform and does not deploy or release any app.

### Applying Terraform {#applying-terraform}

Terraform is applied from a laptop, per environment. The setup (AWS profile, `terraform init`) is in `terraform/README.md`.

```bash
cd terraform/environments/dev    # or prod
terraform plan
terraform apply
```

Read the plan before applying. It must contain the intended change and nothing else. A plan that shows unrelated changes means someone changed the account by hand or applied from an unmerged branch. Stop and find out which.

The prod configuration is shared by every prod instance: one load balancer, one event bus. An apply in `terraform/environments/prod` can affect all of them, even when the edit names a single instance.

Changes that follow an existing pattern, all in `terraform/environments/<environment>/main.tf`:

| Change | Edit |
|:-------|:-----|
| Put an instance in maintenance | Set `maintenance.enabled = true` in the instance's block of the `alb` module. Set it back to `false` to end the maintenance. An instance without a `maintenance` block needs one first, copied from an instance that has it. |
| Add a host name to an instance | Add it to `hosts` of the instance, and to the redirect blocks. The certificate must exist and be listed in `additional_certificate_arns`. |
| Forward one more backend event type to the serverless app | Add it to `detail_type` of the `backend-events-for-sls-<instance>` rule |

A new type must be on that rule before the backend version that emits it is released. When the frontend consumes a new notification from that event, release the frontend first. Then release the serverless app that handles the type, apply Terraform, then release the backend.

In `main.tf` the instances are keyed by their short name: `fioi`, `tez`, `pbl`, `thy`.

The maintenance rule answers every web request on the host named in `maintenance.host` with a fixed page. It stops nothing else: the backend worker, the nightly job, the event rules and open WebSocket connections keep running.

Adding a whole instance is a larger job with manual steps. It is outside this manual. The older page [Creating a new instance]({{ site.baseurl }}{% link algorea/ops/new_instance.md %}) describes it and may be out of date: where it disagrees with the Terraform in AlgoreaOps, the Terraform is right.
