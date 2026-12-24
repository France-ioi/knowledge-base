---
marp: true
theme: default
paginate: true
size: 16:9
title: Algorea Infra & Ops
description: >
  Marp slides for the Infra & Ops manual (docs/algorea/infra/).
  Not a page of the documentation site.
  Preview: npx @marp-team/marp-cli --preview infra-ops.md
published: false
style: |
  section {
    font-family: "Segoe UI", "Helvetica Neue", Arial, sans-serif;
    font-size: 26px;
    padding: 48px 60px 44px;
    background: #f5f7fa;
    color: #142033;
  }
  section h1 {
    font-size: 36px;
    line-height: 1.15;
    margin: 0 0 18px;
    color: #142033;
  }
  section p { margin: 0.35em 0; }
  section ul, section ol { margin: 0.3em 0 0; }
  section li { margin: 0.22em 0; }
  section strong { color: #1f4e79; }
  .kicker {
    margin: 0 0 6px;
    color: #1f4e79;
    font-size: 15px;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }
  table {
    width: 100%;
    font-size: 20px;
    line-height: 1.25;
    border-collapse: collapse;
  }
  th {
    background: #1f4e79;
    color: #fff;
    font-weight: 650;
    text-align: left;
  }
  td, th {
    border-bottom: 1px solid #d5dbe3;
    padding: 6px 10px;
    vertical-align: top;
  }
  section code {
    font-size: 0.86em;
    background: #e6eef5;
    padding: 0.05em 0.28em;
    white-space: nowrap;
  }
  th code {
    background: rgba(255, 255, 255, 0.18);
    color: #fff;
  }
  section.lead::after { color: #8ea0b5; }
  .ver {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
    margin: 8px 0 4px;
  }
  .ver div {
    background: #142033;
    color: #f4f6f8;
    padding: 12px 14px;
  }
  .ver code {
    background: transparent;
    color: #fff;
    display: block;
    font-size: 22px;
    padding: 0;
  }
  .ver span {
    display: block;
    color: #8eb4d4;
    font-size: 16px;
    margin-top: 4px;
  }
  pre {
    font-size: 20px;
    line-height: 1.35;
    background: #142033;
    color: #f4f6f8;
    padding: 16px 20px;
  }
  footer {
    font-size: 14px;
    color: #6b7785;
  }
  section.lead {
    background: #142033;
    color: #f4f6f8;
  }
  section.lead h1 { color: #fff; font-size: 60px; }
  section.lead p { color: #d5deea; font-size: 28px; }
  section.lead .kicker { color: #8eb4d4; }
  section.lead strong { color: #fff; }
  section.compact { font-size: 23px; }
  section.compact h1 { font-size: 32px; margin-bottom: 12px; }
  section.compact table { font-size: 18px; }
  section.compact td, section.compact th { padding: 5px 8px; }
  section img {
    display: block;
    max-width: 100%;
    max-height: 470px;
    margin: 4px auto 0;
  }
  .cols {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 28px;
  }
  .cols h2 {
    font-size: 26px;
    margin: 0 0 8px;
    color: #1f4e79;
  }
  section.dashboard .cols {
    grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
    align-items: center;
  }
  section.dashboard img {
    width: auto;
    max-height: 530px;
  }
  .note {
    margin-top: 14px;
    padding: 10px 14px;
    background: #e8eef5;
    border-left: 5px solid #1f4e79;
    font-size: 22px;
  }
  .warn {
    margin-top: 14px;
    padding: 10px 14px;
    background: #f8efe8;
    border-left: 5px solid #c4552a;
    font-size: 22px;
  }
  section.lead footer { color: #8ea0b5; }
---

<!-- _class: lead -->

<p class="kicker">Operator manual · Dec 2026</p>

# Algorea Infra & Ops

What runs where, how a change reaches production, and where to look when something fails.

<!--
Source: docs/algorea/infra/. Preview this file with:
npx @marp-team/marp-cli --preview docs/algorea/infra/slides/infra-ops.md
Commands stay in the manual. These slides are the map.
-->

---

<!-- _class: compact -->

<p class="kicker">The manual</p>

# Six words

| Word | Meaning |
| --- | --- |
| Environment | `dev` or `prod`. Each is one AWS account. |
| Instance | One customer deployment, with its own public hosts. |
| Version | A tagged revision of an app, such as `v2.67.0`. |
| Deploy | A version published for one instance. It does not serve traffic yet. |
| Release | The one version of an app that is serving one instance. |
| Migration | A database schema change applied to one instance. |

---

<!-- _class: compact -->

<p class="kicker">The manual</p>

# Five repositories

| Repository | Owns |
| --- | --- |
| AlgoreaFrontend | The Angular app |
| AlgoreaBackend | The Go API, the schema, and its migrations |
| AlgoreaServerless | Forum, notifications, live activity, exports, WebSocket |
| AlgoreaOps | Terraform, the deploy pipeline, the AlgOps dashboard |
| AlgoreaConfigs | One branch per app and instance |

Folder layouts, code patterns, and HTTP contracts stay in the repositories.

---

<!-- _class: compact -->

<p class="kicker">Runtime</p>

# The host picks the instance, the path picks the app

![w:1100](request-path.svg)

`/` redirects to the default language. Any other path redirects to `/<lang>/r/<path>`. A maintenance rule per instance sits above these routes. Port 80 redirects to HTTPS.


---

<!-- _class: compact -->

<p class="kicker">Runtime</p>

# AWS: Two accounts, three owners

`dev` and `prod`. Both use `eu-west-3` (Paris). The owner of a resource is where you change it.

| Owner | Creates |
| --- | --- |
| Terraform | Load balancer and its rules, EventBridge, SQS, WebSocket APIs, exports-bucket lifecycle, the AlgOps user pool |
| Serverless Framework, via the pipeline | Lambda functions and their roles; the serverless DynamoDB tables |
| By hand | Aurora, CloudFront, certificates, DNS, Parameter Store, and the registration of each `released` alias in its target group |

Terraform creates each target group empty. A release does not register the alias.

---

<!-- _class: compact -->

<p class="kicker">Runtime</p>

# One instance is one customer

Prod instances share the account, the load balancer, the event bus, and the pipelines. They do not share functions, database credentials, or DynamoDB tables.

| Instance | Customer | Hosts |
| --- | --- | --- |
| `fioi-prod` | France-IOI | `parcours.algorea.org`, `*.france-ioi.org` |
| `tez-prod` | Opentezos | `opentezos.com` |
| `pbl-prod` | Skolar | `skolar.probabl.ai` |
| `thy-prod` | Thymio Lab | `lab.thymio.org` |
| `dev` | Development | `dev.algorea.org`, `telecom-paris.france-ioi.org` |

`beoi` runs in an account operated by beOI. This manual does not describe it.

<!--
telecom-paris.france-ioi.org also matches *.france-ioi.org. DNS sends that name to the dev load balancer.
The instance name is the Serverless stage, the config-branch suffix, the middle of each Lambda name, the Parameter Store path, and the event source.
fioi-prod: branch backend_fioi-prod, function alg-backend-fioi-prod-server, parameters /alg/fioi-prod/, events from algoreabackend.fioi-prod.
-->

---

<p class="kicker">Runtime</p>

# Four functions

| Function | Role |
| --- | --- |
| `alg-frontend-<instance>-static-serve` | HTML shell. Timeout 3 s. |
| `alg-backend-<instance>-server` | Go API. Timeout 21 s. At most 40 concurrent executions. |
| `alg-backend-<instance>-worker` | Propagation, exports, deletion of temporary users at 02:30 UTC. Timeout 900 s. Admin credentials. |
| `alg-serverless-<instance>-server` | `/sls`, WebSocket messages, and backend events. One function. |

The two backend functions are built from the same version and released together.

---

<p class="kicker">Runtime</p>

# A release moves the `released` alias

Every function gets an alias named `released` at its first release.

The load balancer, the EventBridge rules, and the WebSocket API call that alias. They never call a numbered Lambda version.

**A release moves the alias.** That is the whole mechanism behind deploy and release.

---

<!-- _class: compact -->

<p class="kicker">Runtime</p>

# The frontend is served from three places

| Part | Served by | Cache |
| --- | --- | --- |
| HTML shell, with `config.js` inlined | Frontend Lambda | 60 seconds, plus an ETag |
| JS, CSS, and fonts of a version | CloudFront, `/frontend/releases/v<version>/` | One year. The path changes with the version. |
| Logo and favicon of an instance | CloudFront, `/frontend/assets/<instance>/` | Not versioned. The file keeps its name. |

A released shell reaches a browser that reloads within about a minute. A tab left open shows a "new version" prompt after inactivity.

---

<!-- _class: compact -->

<p class="kicker">Runtime</p>

# Where the data lives

| Store | Used by |
| --- | --- |
| Aurora MySQL, one database per instance | Backend server and worker. Address and credentials are in Parameter Store. |
| DynamoDB, seven tables per instance | Serverless: forum, notifications, connections, stats, active users, task activity, task stats |
| S3 `alg-public` (prod) | CloudFront. Also export files, which CloudFront refuses and a signed URL serves. |
| S3 `alg-ops` (prod) | Deploy artifacts, Terraform state, prod load-balancer logs |

Dev uses `alg-public-dev` and `alg-ops-dev`.

---

<p class="kicker">Runtime</p>

# Production database: Aurora MySQL Serverless

- **Serverless scales compute.** Aurora adjusts CPU and memory as load changes, within a configured range measured in Aurora Capacity Units (ACUs).
- **A reader replica helps if the writer fails.** It can serve read-only queries and be promoted to writer. It shares the cluster's data, so it won't undo an accidental delete.
- **Point-in-time restore recovers earlier data.** Choose a time before the mistake, within the backup window. Aurora creates a **new cluster** with the data from that time and leaves the live one untouched.

---

<p class="kicker">Runtime</p>

# The apps exchange events, not calls

The backend does not call the serverless app. The serverless app does not call the backend worker.

1. The backend server writes an event to the SQS queue `algorea`.
2. The `sqs2eventbridge` Lambda moves it onto the EventBridge bus `algorea`.
3. A rule matches the source and the type, and invokes the `released` alias of the target.

The queue and the bridge are shared by every instance of the environment. Sources look like `algoreabackend.fioi-prod`.

---

<!-- _class: compact -->

<p class="kicker">Runtime</p>

# Four rules

| Rule | Events | Target |
| --- | --- | --- |
| `backend-events-for-sls-<instance>` | Submission, grade, unlock, thread status, export completed | Serverless Lambda |
| `backend-propagation-requested-<instance>` | Propagation requested | Worker. Two retries within five minutes. |
| `sls-group-results-export-requested-<instance>` | Export requested | Worker. One retry within one hour. |
| `backend-delete-temp-users-<instance>` | Every night at 02:30 UTC | Worker, `delete-temp-users` |

In dev, the same rules have no instance suffix. Propagation recomputes permissions and results after a write.

---

<p class="kicker">Runtime</p>

# WebSocket

API Gateway is used for WebSockets only.

Each instance has one API, `alg-sls-<instance>`, and one stage named after the instance. Its three routes invoke the `released` alias of the serverless Lambda.

The URL is a Terraform output. Two files must carry the same value:

- `slsWsUrl` in the frontend `config.js`
- `APIGW_ENDPOINT` in the serverless `.env`

---

<p class="kicker">Runtime</p>

# AlgOps is the control plane

**AlgOps** is the one dashboard for every instance. It runs in the prod account: a static app on CloudFront, the Lambda `alg-algops-backend`, and a Cognito pool `alg-ops` (`viewer`, `operator`, `admin`).

It does not build or deploy. It starts a CircleCI pipeline of AlgoreaOps, records the result, and moves the `released` alias.

---

<p class="kicker">Runtime</p>

# Legacy search

Search still answers via `searchApiUrl` and is due to be replaced.

This manual does not cover changes to it.

---

<p class="kicker">Configuration</p>

# Config as code

The configuration is packaged when the app is deployed for that instance. It serves traffic when that deployment is released.

| What | Where |
| --- | --- |
| App settings, no secrets | AlgoreaConfigs, branch `<app>_<instance>` |
| Secrets and connection settings | Parameter Store, `/alg/<instance>/` |
| Routing, hosts, event rules | Terraform in AlgoreaOps |

**Config-only change:** Push to the instance's config branch, deploy the app version that's already released, then release the new deployment.

---

<!-- _class: compact -->

<p class="kicker">Configuration</p>

# One branch per app and instance

`frontend_`, `backend_`, and `serverless_` for `fioi-prod`, `tez-prod`, `pbl-prod`, `thy-prod`, and `dev`. There is no main line of code.

| Branch | Holds |
| --- | --- |
| Frontend | `config.js`, `build-config.yaml`, optional CSS and files under `src/assets/` |
| Backend | One `.env` of `ALGOREA_*` variables, passed to both backend functions |
| Serverless | One `.env`: backend public key, WebSocket endpoint, exports bucket, ops bucket |

Languages in `build-config.yaml` must be among `en`, `fr`, `de`, `it`, `nl`. Database, login-module, and token settings are not in the backend `.env`.

---

<!-- _class: compact -->

<p class="kicker">Configuration</p>

# Secrets are copied in at deploy time

Parameter Store, in the account of the environment. Nothing secret is in a repository.

| Parameter | Read by |
| --- | --- |
| `/alg/<instance>/Database` | Server uses `user`. Worker and migrations use `adminUser`. |
| `/alg/<instance>/Auth` | Backend: login-module URL, client id, client secret |
| `/alg/<instance>/Token` | Backend: platform name and the key pair |

The running function keeps the values from its deploy. To apply an edit: change the parameter, push a commit on `backend_<instance>` (empty is enough), deploy the version that is already released, then release it.

A migration reads `Database` each time it runs. The public key in the serverless `.env` must match `Token`.

---

<p class="kicker">Shipping</p>

# From request to live traffic

<div class="cols">

<div>

## From request to merge

1. **Receive** a change request.
2. **Analyze and develop** on a feature branch.
3. **Open a PR.** CI runs checks; push fixes and rerun as needed.
4. **Review and merge** to `master` once checks pass.

</div>

<div>

## From merge to live

5. **Cut a version.** Run the `release` skill to update the changelog and push a tag.
6. **Let tag CI run.** Build once for all instances where needed; wait for AlgOps to show `ready`.
7. **Deploy in AlgOps.** Pick the app version and instance. The pipeline publishes a new Lambda version.
8. **Release in AlgOps.** Select the deployment. The instance starts serving it.

</div>

</div>

<div class="note">A hotfix follows the same path as a patch version. Backend migrations, if needed, are a separate action.</div>

---

<!-- _class: compact -->

<p class="kicker">Shipping</p>

# Steps 1–4 · From request to merge

1. A change request comes in.
2. Analyze it and develop on a feature branch. The analysis and implementation are outside this walkthrough.
3. Open a pull request into `master`. CI runs the checks below. Push fixes and rerun checks as needed.
4. Review the PR and merge once it's approved and the checks pass. Never commit feature changes directly to `master`.

| App | CI checks |
| --- | --- |
| Frontend | Lint, unit tests, coverage reporting, Playwright end-to-end tests, and build |
| Backend | Lint, tests including database integration, Codecov, vulnerability check, and migration testing on a large dataset when needed |
| Serverless | Lint, unit tests, and end-to-end tests |

**Backend:** The coverage requirement is **100%**.

<!--
Two older GitHub Actions on the backend start on every push to master and then wait for approval. They are not part of this workflow.
-->

---

<p class="kicker">Shipping</p>

# Step 5 · Cut a version manually

After the merge, someone runs the app repository's `release` skill on a clean, up-to-date `master`.

1. Review the changes since the previous tag. Choose a **patch** for a fix or a **minor** for a typical new feature.
2. Write the changelog entry and commit it.
3. Create the Git tag `vX.Y.Z`; push the tag and the changelog commit.
4. Publish a GitHub release. The skill does this for the frontend and serverless app. For the backend, tag CI publishes it with the binaries.

<div class="note">A GitHub release records an app version. It does not release a deployment in AlgOps.</div>

---

<!-- _class: compact -->

<p class="kicker">Shipping</p>

# Step 6 · Tag CI prepares the app version

Pushing the tag starts CI automatically. It builds without instance configuration; the resulting version can be deployed to any instance.

| App | What tag CI prepares |
| --- | --- |
| Frontend | Compiles all supported languages and uploads the versioned HTML and assets to S3 under `/frontend/releases/vX.Y.Z/`. CloudFront serves them. |
| Backend | Compiles the binaries and attaches them to the GitHub release it publishes. |
| Serverless | No build at this step. Deploy uses the source at the tag. |

CI reports the app version's status to the **AlgOps backend**. Wait for `ready` before deploying.

---

<!-- _class: compact -->

<p class="kicker">Shipping</p>

# The AlgOps deployment dashboard

![w:1040](algops-deployment.jpg)

Rows are instances, columns are apps. The checked version is the release. Deploy, release, and migrations start in that cell.

---

<!-- _class: compact -->

<p class="kicker">Shipping</p>

# Step 7a · Choose the version and fetch the inputs

In AlgOps, open the app's cell for the target instance and choose the requested `ready` version. The quick button picks the latest ready version, which may not be the one you want. Deploy needs the `operator` group, but no danger switch.

AlgOps starts the AlgoreaOps deploy pipeline in CircleCI. The pipeline fetches:

- **The selected app version:** frontend HTML from the versioned S3 build via CloudFront, the backend binary from the GitHub release, or serverless source from the Git tag.
- **The instance configuration:** the tip of `<app>_<instance>` in AlgoreaConfigs. For the backend, the pipeline also reads that instance's values from AWS Parameter Store.

---

<!-- _class: compact -->

<p class="kicker">Shipping</p>

# Step 7b · Package and publish to Lambda

| App | How the pipeline packages it for the instance |
| --- | --- |
| Frontend | Inlines the instance's `config.js` into the versioned `index.html` for each configured language. Lambda serves that HTML; compiled assets stay in S3. |
| Backend | Builds Lambda archives containing the downloaded binary and packaged settings. Instance settings from the config branch and Parameter Store are applied separately as Lambda environment variables. |
| Serverless | Packages the tagged source and applies the instance configuration. |

The pipeline publishes a new AWS Lambda version and AlgOps shows it as `deployed`. If the full version already exists for the instance, the pipeline reuses it. Several deployments can sit in the same cell.

<div class="note">The <code>released</code> alias does not move. The previous Lambda version still serves traffic, though custom assets and stack resources can change at deploy time.</div>

---

<p class="kicker">Shipping</p>

# Step 7c · What makes up the deployed version

AlgOps identifies a deployment by three inputs: the selected app version, the config commit for that instance, and the deploy-script commit.

<div class="ver"><div><code>2.94.2</code><span>app version</span></div><div><code>3fa91c2</code><span>config commit</span></div><div><code>5b2539a</code><span>deploy-script commit</span></div></div>

The full version joins them with hyphens: `2.94.2-3fa91c2-5b2539a`. The Git tag begins with `v`; the full version shown in AlgOps does not.

If that full version is already deployed for the app and instance, AlgOps reports “Already deployed — nothing changed.”

---

<!-- _class: compact -->

<p class="kicker">Shipping</p>

# Step 8 · Release the deployment to serve traffic

1. In AlgOps, unlock the **Danger switch**. It relocks after five minutes.
2. Choose the deployment by its full version, for example `2.94.2-3fa91c2-5b2539a`.
3. Click **Release**. This moves the `released` alias for that app and instance. For the backend, it moves both the server and worker aliases.
4. Verify the instance: load the site and, for the backend, check `https://<host>/api/status`. New requests switch immediately; the frontend shell cache may take up to a minute to catch up.

<div class="note">A release on <code>dev</code> is optional. If the frontend changelog calls for a newer backend, release the backend first.</div>

---

<p class="kicker">Shipping</p>

# Frontend previews and translations

English copy is in AlgoreaFrontend. The other languages are in Crowdin. The translation files are not in git. CircleCI downloads them on `master` and on a version tag.

- `master` is built in `en`, `fr`, `de`, `it`, `nl` for the preview at `dev.algorea.org`.
- Feature branches get an English-only preview at `dev.algorea.org/branch/<branch>/`, without Crowdin. Backend and serverless do not publish previews.
- Previews do not release an instance. Deploy and release do not call Crowdin; they use the files of the version.
- A translation reaches an instance only inside a later version. A translation-only fix needs a commit on `master` first.
- An untranslated string ships in English. It does not fail the build.

Activity titles are content in the backend, not these strings. The instance's `build-config.yaml` selects which languages it serves.

---

<p class="kicker">Shipping</p>

# Rolling back

Release the previous deployment again, with the danger switch unlocked. It stays in the cell until someone deletes it. If it was deleted, deploy that version again, then release it.

<div class="warn">A rollback moves the function back. It does not undo a migration, and it does not restore a custom asset that a deploy replaced.</div>

Keep the last known-good deployment until the new release has proved itself.

---

<p class="kicker">Shipping</p>

# A migration is a separate action

Releasing a backend does not migrate its database. Migrating does not release anything.

A migration needs a `ready` version. It does not need that version to be deployed.

In the backend cell of the instance: **DB migrations**, choose the version, unlock the danger switch, **Run db-migrate**. The job applies every migration not yet recorded, with `adminUser` from Parameter Store. Undo reverts the last one, one per run.

There is no fixed order. A new column the old code ignores can be applied before the release. A removed column, only after. Run the two close together.

---

<!-- _class: compact -->

<p class="kicker">Shipping</p>

# AlgoreaOps ships on `v3`

GitHub shows `master` as the default branch. `master` has no pipeline. Base every change on `v3`.

| What changes | How it ships |
| --- | --- |
| `terraform/` | Merge to `v3`, then `terraform apply` from a laptop |
| Deploy scripts and Lambda packaging | Merge to `v3`. The next app deploy picks them up. |
| The AlgOps dashboard | Merge to `v3`. The push deploys it to production. |

A push to `v3` does not apply Terraform, and it does not deploy or release any app.

The same workflow still starts `search-deploy` for the legacy search service.

---

<!-- _class: compact -->

<p class="kicker">Shipping</p>

# Terraform: Infrastructure-as-code

```bash
cd terraform/environments/prod   # or dev
terraform plan
terraform apply
```

Read the plan before applying. It must contain the intended change and nothing else. An apply in prod can affect every prod instance: one load balancer, one event bus.

| Change | Where |
| --- | --- |
| Put an instance in maintenance | `maintenance.enabled` in that instance's block |
| Add a host name | `hosts`, the redirect blocks, and a certificate already listed |
| Forward one more backend event | `detail_type` of `backend-events-for-sls-<instance>` |

Maintenance answers web requests with a fixed page. The worker, the nightly job, the event rules, and open WebSockets keep running. Adding a whole instance is outside this manual.

---

<p class="kicker">Diagnosis</p>

# Before anything else

1. **Name the instance** from the host, for example `fioi-prod`. Everything after that uses `<instance>`.
2. **See what changed.** Open AlgOps on that row. A release just before the failure is the first suspect.
3. **Roll back first** when a release is the suspect, then investigate.

<div class="warn">A migration that already ran is not undone by a rollback.</div>

The manual's commands assume an AWS profile for that account and `AWS_REGION=eu-west-3`. Two of them cover almost every case: tail the function logs, and read the `released` alias. Its description holds the full version and the deploy date.

---

<!-- _class: compact -->

<p class="kicker">Diagnosis</p>

# Backend issue? Start with CloudWatch logs

Backend Lambdas send logs to CloudWatch as they run. Ask an agent with a strong reasoning model and AWS read access to check a narrow time window.

- **Where:** the instance and the backend function: server for API requests, worker for background jobs.
- **What:** the exact failing action or endpoint, error or status code, and request ID if available.
- **When:** the timestamp with its time zone. Start with a few minutes on either side.

Give the agent the **France-IOI Knowledge Base** and the **relevant code repositories** so it can connect log entries to the system and the code that produced them.

---

<!-- _class: compact dashboard -->

<p class="kicker">Diagnosis · CloudWatch</p>

# `algorea`: platform metrics

<div class="cols">

<div>

![CloudWatch dashboard showing activity, Aurora, Lambda, and load balancer metrics](cloudwatch-algorea.png)

</div>

<div>

## What changed when the issue started?

- **Activity:** active users across instances.
- **Database:** Aurora capacity, CPU, throughput, connections, and query rate.
- **Requests:** Lambda runs, duration and errors; load balancer response times and HTTP errors.

Set the time range around the incident and compare the panels for changes at the same time.

</div>

</div>

---

<!-- _class: compact dashboard -->

<p class="kicker">Diagnosis · CloudWatch</p>

# `alg-service-logs`: backend request logs

<div class="cols">

<div>

![CloudWatch dashboard showing route summaries, slow requests, and errors; identifying log details masked](cloudwatch-service-logs.png)

</div>

<div>

## Which requests were affected?

- **By route:** compare request counts, errors, and p95 latency.
- **Individual requests:** find requests over five seconds and recent 5xx responses.
- **Warnings and errors:** use the timestamp and log stream to narrow the investigation.

Identifying details are masked in this screenshot.

</div>

</div>

---

<!-- _class: lead -->

<p class="kicker">Infra & Ops</p>

# The pages stay the procedure

**Runtime** names what is running.
**Configuration** says when a setting takes effect.
**Shipping a change** is the only path to production.
**Diagnosis** is the page to open when an instance is already failing.
