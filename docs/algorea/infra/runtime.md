---
title: Runtime
parent: Infra & Ops
nav_order: 10
permalink: /infra/runtime/
---

# Runtime

What is running, where, and under which name. The other pages of [Infra & Ops]({{ site.baseurl }}{% link algorea/infra/infra.md %}) refer to the names defined here.

## Environments

There are two environments, `dev` and `prod`. Each is one AWS account, and both use the region `eu-west-3` (Paris).

Three tools create the resources, and knowing which one owns a resource tells you where to change it.

| Owner | Resources | Where |
|:------|:----------|:------|
| Terraform | Load balancer, its listener rules and target groups; EventBridge bus, rules and schedules; SQS queue; WebSocket API Gateways; lifecycle of the exports bucket; the AlgOps user pool | AlgoreaOps, `terraform/environments/dev` and `terraform/environments/prod` |
| Serverless Framework, run by the deploy pipeline | Lambda functions and their IAM roles; the DynamoDB tables of the serverless app | AlgoreaOps `src/frontend-sls`, `src/backend-sls`; AlgoreaServerless `serverless.yml` |
| By hand or by one-off scripts | Aurora database, CloudFront distributions, certificates, DNS records, Parameter Store values, the registration of each function's `released` alias in its target group | Not in Terraform. Terraform creates each target group empty: it declares no target and no permission for the load balancer to invoke the function. The registration is done once per function, and a release does not touch it. |

## Instances

One instance is one customer deployment. All prod instances share the prod account, the load balancer, the event bus and the pipelines. They do not share Lambda functions, database credentials or DynamoDB tables.

| Instance | Customer | Hosts | Rule number |
|:---------|:---------|:------|:------------|
| `fioi-prod` | France-IOI | `parcours.algorea.org`, `*.parcours.algorea.org`, `*.france-ioi.org` | 01 |
| `tez-prod` | Opentezos | `opentezos.com`, `*.opentezos.com` | 10 |
| `pbl-prod` | Skolar | `skolar.probabl.ai` | 11 |
| `thy-prod` | Thymio Lab | `lab.thymio.org` | 12 |
| `dev` | Development | `dev.algorea.org` (99), `telecom-paris.france-ioi.org` (80) | 99, 80 |

The instance name is the key to everything else. It is the Serverless stage, the suffix of the config branches, the middle of each Lambda name, the Parameter Store path and the EventBridge event source. For `fioi-prod`: branch `backend_fioi-prod`, function `alg-backend-fioi-prod-server`, parameters under `/alg/fioi-prod/`, events from `algoreabackend.fioi-prod`.

The rule number is the last two digits of the instance's load balancer rule priorities. The numbering scheme is in `terraform/modules/alb/README.md` in AlgoreaOps.

`dev` is the name of an environment and of the one instance AlgOps manages in it. The dev load balancer routes two hosts, each to its own target groups: `dev.algorea.org` to `alg-<app>-dev` and `telecom-paris.france-ioi.org` to `alg-<app>-telecomparis`. `dev.algorea.org` also carries the frontend previews of branches and of `master`, described in [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#develop-and-merge).

`telecom-paris.france-ioi.org` also matches the `*.france-ioi.org` pattern of `fioi-prod`. The two load balancers are in different accounts, and DNS sends that one name to the dev load balancer.

beOI Lab is one more instance (`beoi` in AlgOps). It runs in a separate AWS account operated by beOI and is not described in this manual.

## Request path

```mermaid
flowchart LR
  Browser -->|"<b>www.instance-domain.org</b><br/>/#lt;lang#gt;/ (app root), /api, /sls"| ALB
  Browser <-->|WebSocket| WsApi["API Gateway<br/>(only WS)"]
  ALB -->|"/#lt;lang#gt;/*"| Frontend[Frontend Lambda]
  ALB -->|"/api/*"| Server[Backend server Lambda]
  ALB -->|"/sls/*"| Sls[Serverless Lambda]
  WsApi <--> Sls
  Server --> Db[(Aurora MySQL)]
  Server -->|events| Queue[SQS queue]
  Queue --> Bridge[sqs2eventbridge Lambda]
  Bus@{ shape: h-cyl, label: "EventBridge bus" }
  Bridge --> Bus
  Sls <-->|events| Bus
  Bus --> Worker[Backend worker Lambda]
  Worker --> Db
  Sls --> Dynamo[(DynamoDB)]
  Browser -->|"JS, CSS, fonts, images<br/>(mentionned in html)"| CDN[CloudFront]
  CDN -->|"/frontend/releases/*"| Releases[("S3 public bucket, per app version<br/>(JS, CSS, ...)")]
  CDN -->|"/frontend/assets/*"| Assets[("S3 public bucket, per instance<br/>(custom icons, fonts, ...)")]
```

One load balancer per environment receives every HTML and API request. It picks the instance from the host name and the app from the path.

| Path | Goes to |
|:-----|:--------|
| `/<lang>/*` (the languages of the instance, for example `/fr/*`) | Frontend Lambda |
| `/api/*` | Backend server Lambda |
| `/sls/*` | Serverless Lambda |
| `/` | Redirect to the default language of the instance |
| Anything else (so unknow path) | Redirect to `/<lang>/r/<path>` (which can be handled by the frontend) |

A maintenance rule per instance sits above these. When enabled it answers every request on the host with a fixed page. Port 80 redirects to HTTPS.

## Lambda functions

| Function | Role | Notes |
|:---------|:-----|:------|
| `alg-frontend-<instance>-static-serve` | Returns the HTML shell (the page that loads the app) for the language in the path | The shell and the instance's `config.js` are built into the function. Timeout 3 s. |
| `alg-backend-<instance>-server` | The Go API | Timeout 21 s. At most 40 concurrent executions. |
| `alg-backend-<instance>-worker` | Asynchronous backend jobs: propagation, group-results export, nightly deletion of temporary users (02:30 UTC) | Timeout 900 s. Connects to the database with the admin credentials. |
| `alg-serverless-<instance>-server` | REST under `/sls`, WebSocket messages, consumer of backend events | One function for the three kinds of input. |

Every function gets an alias named `released` at its first release. The load balancer target groups, the EventBridge rules and the WebSocket API all call the alias, never a numbered Lambda version. A release moves the alias. That is the whole mechanism behind [deploy and release]({{ site.baseurl }}{% link algorea/infra/shipping.md %}).

The two backend functions are built from the same version and released together.

## Frontend: shell and assets

The frontend is served from two places with two cache policies, and the difference matters when a change seems not to arrive.

| Part | Served by | Cache |
|:-----|:----------|:------|
| HTML shell, with `config.js` inlined | Frontend Lambda, on the instance host | 60 seconds, plus an `ETag` |
| JavaScript, CSS, fonts of a version | CloudFront (`static5.algorea.org`), path `/frontend/releases/v<version>/` | One year. The path changes with each version. |
| Custom assets of an instance (logo, favicon) | CloudFront, path `/frontend/assets/<instance>/` | Not versioned: a changed file keeps its name and replaces the old one |

A released frontend change reaches a browser that reloads within about a minute. A tab that stays open shows a "new version" prompt after a period of inactivity. Details of the asset hosting and of that prompt are in `docs/architecture/build-deploy.md` in AlgoreaFrontend.

## Data

| Store | Used by | Names |
|:------|:--------|:------|
| Aurora MySQL | Backend server and worker | One database per instance. Address and credentials are in Parameter Store. |
| DynamoDB | Serverless | Seven tables per instance: `alg-sls-<instance>-forum`, `-notifications`, `-connections`, `-stats`, `-active-users`, `-user-task-activities`, `-user-task-stats` |
| S3 public bucket (`alg-public` in prod, `alg-public-dev` in dev) | CloudFront; serverless and backend worker for exports | `frontend/releases/`, `frontend/assets/`, and `temp-files/signed-url-access/` |
| S3 ops bucket (`alg-ops` in prod, `alg-ops-dev` in dev) | The deploy pipeline, Terraform | Serverless deployment artifacts, `deployments/<app>/<instance>/<full version>/`, Terraform state, load balancer access logs under `logs/` (prod only) |

Objects under `temp-files/signed-url-access/` are export files. CloudFront refuses that path. They are reachable only through a signed S3 URL and expire by a lifecycle rule. The feature is described in [Group Results Export]({{ site.baseurl }}{% link algorea/exports/group-results-export.md %}).

### Production database: Aurora MySQL Serverless

The production backend uses Aurora MySQL Serverless. It is still a MySQL-compatible database; *Serverless* describes how Aurora scales compute. Each serverless DB instance adjusts its CPU and memory as load changes, within the cluster's configured range of Aurora Capacity Units (ACUs). See [Aurora Serverless capacity settings](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-administration.html).

**A reader replica is for availability and read capacity.** It can serve read-only queries, and Aurora can promote it to writer if the current writer fails. A reader in another Availability Zone also helps if the writer's zone fails. The instances share the same cluster storage, so a deletion on the writer is reflected on the reader. A reader is not a backup. See [High availability for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html).

**Point-in-time restore is for recovering earlier data.** Aurora's continuous backups let you restore the cluster to a chosen timestamp, such as just before an accidental delete. In the RDS console, check the cluster's earliest and latest restorable times to see what's available. The restore creates a **new cluster** at that point in time; it does not rewind the live cluster or switch any application over. You can inspect the restored data and recover what you need without immediately redirecting production. See [Aurora backups and restores](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html).

## Events

The backend does not call the serverless app, and the serverless app does not call the backend worker. They exchange events.

1. The backend server writes an event to the SQS queue `algorea`.
2. The `sqs2eventbridge` Lambda moves it to the EventBridge bus `algorea`.
3. A rule on the bus matches the event source (`algoreabackend.<instance>` or `algoreaserverless.<instance>`) and its type, and invokes the `released` alias of the target function.

| Rule (prod name) | Events | Target |
|:-----------------|:-------|:-------|
| `backend-events-for-sls-<instance>` | `submission_created`, `grade_saved`, `items_unlocked`, `thread_status_changed`, `group_results_export_completed` | Serverless Lambda |
| `backend-propagation-requested-<instance>` | `propagation_requested` | Backend worker, which runs `propagation --max-duration=900s`. Two retries within five minutes. |
| `sls-group-results-export-requested-<instance>` | `group_results_export_requested` | Backend worker. One retry within one hour. |
| `backend-delete-temp-users-<instance>` (schedule) | Every night at 02:30 UTC | Backend worker, `delete-temp-users` |

In the dev environment the same rules exist without the instance suffix.

Propagation is the recomputation of permissions and results after a write. It is explained in [Propagations]({{ site.baseurl }}{% link algorea/backend/propagations.md %}). The event envelope and types are in `docs/architecture/events.md` of AlgoreaBackend and of AlgoreaServerless.

## WebSocket

API Gateway is used for WebSockets only. Each instance has one WebSocket API named `alg-sls-<instance>` with one stage named after the instance. Its three routes invoke the `released` alias of the serverless Lambda.

The URL is a Terraform output. It appears in two config files that must agree with it: `slsWsUrl` in the frontend `config.js`, and `APIGW_ENDPOINT` in the serverless `.env`.

## Supporting services

| Service | Use |
|:--------|:----|
| Parameter Store | Secrets and connection settings of each instance, under `/alg/<instance>/`. See [Configuration]({{ site.baseurl }}{% link algorea/infra/configuration.md %}#secrets). |
| CloudWatch Logs | One log group per function: `/aws/lambda/<function name>`. Backend and frontend logs are kept 90 days. |
| Sentry | Errors raised in the browser by the frontend. The project is set by `sentryDsn` in the frontend `config.js`. |
| Login module | Authentication is delegated to an external OAuth server, which is not part of this platform. See [Login Workflows]({{ site.baseurl }}{% link algorea/auth/login-workflow.md %}). |

## AlgOps

[AlgOps](https://static5.algorea.org/opsfrontend) is the dashboard from which versions are deployed and released and migrations are run. There is one AlgOps for all instances. It runs in the prod account: a static app behind CloudFront, a Lambda named `alg-algops-backend`, and a Cognito user pool named `alg-ops` whose groups are `viewer`, `operator` and `admin`.

AlgOps does not build or deploy anything itself. It starts a CircleCI pipeline of the AlgoreaOps repository, records what the pipeline reports, and moves the `released` alias. Its use is described in [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}).

## Legacy search {#legacy-pieces}

The browser calls the search Lambda directly through `searchApiUrl` in the frontend `config.js`. It still answers search requests and is due to be replaced by the serverless app.

This manual does not cover changes to it.
