---
title: Configuration
parent: Infra & Ops
nav_order: 20
permalink: /infra/configuration/
---

# Configuration

Where the configuration of an instance lives, what an operator may change in it, and when a change takes effect.

The short version: **a commit in AlgoreaConfigs changes nothing by itself.** The configuration is packaged with the app when the app is deployed for that instance, and it serves traffic when that deploy is released.

## Where configuration lives

| What | Where | Changed by |
|:-----|:------|:-----------|
| Settings of an app for an instance, no secrets | [AlgoreaConfigs](https://github.com/France-ioi/AlgoreaConfigs), one branch per app and instance | A commit, then a deploy and a release |
| Secrets and connection settings | AWS Parameter Store, under `/alg/<instance>/` | An edit in AWS, then a deploy and a release of the backend |
| Routing, hosts, event rules | Terraform in AlgoreaOps | See [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#changing-algoreaops) |

## AlgoreaConfigs

The repository has no main line of code. Each branch is the configuration of one app for one instance, named `<app>_<instance>`:

```text
frontend_fioi-prod    backend_fioi-prod    serverless_fioi-prod
frontend_tez-prod     backend_tez-prod     serverless_tez-prod
frontend_pbl-prod     backend_pbl-prod     serverless_pbl-prod
frontend_thy-prod     backend_thy-prod     serverless_thy-prod
frontend_dev          backend_dev          serverless_dev
```

The repository README explains how to check out every branch side by side as git worktrees. A change is a normal commit pushed to the instance branch.

### Frontend branch

| File | Content |
|:-----|:--------|
| `src/assets/config.js` | The runtime configuration of the app: API paths (`apiUrl`, `slsApiUrl`, `slsWsUrl`), login server and client id, default activity, languages, titles, theme, feature flags, content security policy, left menu tabs, redirects |
| `build-config.yaml` | How the HTML shell is assembled: `languages`, `assetDomain`, `customAssetPath`, `fontPreloads`, `customHeadTags`, `customStyleFile` |
| `custom-style.css` (optional) | CSS injected in the shell, typically to override colour tokens |
| Other files under `src/assets/` (optional) | Custom assets of the instance: favicon, logo, web manifest |

The languages listed in `build-config.yaml` must be among those the frontend is built in (`en`, `fr`, `de`, `it`, `nl`). The strings for those languages are compiled into the frontend version. See [Frontend translations]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#frontend-translations). The keys of `config.js` are defined by the frontend. Its architecture map in AlgoreaFrontend describes them.

### Backend branch

One file, `.env`, with `ALGOREA_*` variables: logging, event dispatcher and queue, CORS, query time limit. Every `ALGOREA_*` variable in the file is passed to both backend functions. The meaning of each key is in `docs/architecture/configuration.md` in AlgoreaBackend.

Database, login-module and token settings are not in this file. They come from Parameter Store.

### Serverless branch

One file, `.env`: the backend public key used to verify tokens, the WebSocket endpoint (`APIGW_ENDPOINT`), the exports bucket, the ops bucket. The variables are described in `docs/architecture/configuration.md` in AlgoreaServerless.

## Making a config change live

1. Commit and push to the branch of the app and instance, for example `frontend_fioi-prod`.
2. In AlgOps, deploy that app for that instance. Open **Deploy** and choose the version that is currently released, so that only the configuration changes. The quick button deploys the latest version, which may be newer. The deploy always packages the tip of the config branch.
3. In AlgOps, release the new deployment.

Steps 2 and 3 are the ordinary deploy and release described in [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#deploy).

A deployment in AlgOps is identified by a full version made of three parts:

```text
2.94.2-3fa91c2-5b2539a
│      │       └ commit of the deploy scripts in AlgoreaOps
│      └ commit of the config branch
└ app version
```

This is how to tell which configuration a running instance has: open the released deployment in AlgOps and follow its `config` link to the commit in AlgoreaConfigs.

If the three parts are unchanged, the pipeline finds the deployment already present and does nothing. AlgOps then reports "Already deployed — nothing changed".

## What a frontend deploy changes, and when

A frontend deploy does two things with the config branch, and only one of them waits for the release.

```mermaid
flowchart TD
  Commit[Commit on the frontend config branch] --> Deploy[Deploy in AlgOps]
  Deploy -->|"files under src/assets, when customAssetPath is set"| Bucket[Copied to the public bucket]
  Deploy -->|"config.js, head tags, custom style, font preloads"| Version[New version of the frontend Lambda]
  Bucket --> LiveNow[Visible without a release]
  Version -->|Release in AlgOps| Alias[released alias moves]
  Alias --> LiveLater[Visible after the release]
```

| Part of the config | Takes effect |
|:-------------------|:-------------|
| `config.js`, `customHeadTags`, `customStyleFile`, `fontPreloads`, `languages` | At release. They are written into the HTML shell inside the Lambda. |
| Files under `src/assets/` when `customAssetPath` is set | At deploy. They are copied to `customAssetPath` on the public bucket, where the released version already reads them. |

The consequence: replacing a logo under the same file name changes it for the live site with no release, once the deploy has run and the CDN and browser caches have expired. Rolling back the release does not bring the old file back. To switch an asset at release time, give the new file a new name. The copy never deletes files from the bucket.

When `customAssetPath` is not set, nothing is copied.

## Secrets

Secrets are in AWS Systems Manager Parameter Store, in the account of the environment, region `eu-west-3`. No secret is in a repository.

| Parameter | Fields | Read by |
|:----------|:-------|:--------|
| `/alg/<instance>/Database` | `addr`, `dbname`, `user`, `passwd`, `adminUser`, `adminPasswd` | Backend server (`user`), backend worker and migrations (`adminUser`) |
| `/alg/<instance>/Auth` | `loginModuleURL`, `clientID`, `clientSecret` | Backend |
| `/alg/<instance>/Token` | `platformName`, `privateKey`, `publicKey` | Backend |

Each parameter holds one JSON object with the fields listed. Operators with AWS access to the account can read and edit them. The deploy pipeline reads them through its CircleCI contexts (`aws-dev`, `aws-prod`).

**The backend reads these parameters when it is deployed, not when it runs.** The values are copied into the Lambda version. To apply a changed parameter:

1. Edit the parameter in Parameter Store.
2. Push a commit to the `backend_<instance>` branch. An empty commit is enough.
3. In AlgOps, deploy the backend version that is currently released for that instance.
4. Release the new deployment.

Step 2 is needed because a parameter is not part of the full version. Without a new config commit, the pipeline finds the same full version already deployed, skips the deploy, and the old values stay.

Until step 4, the running backend still uses the old values.

A migration is the exception: it reads `/alg/<instance>/Database` each time it runs.

The public key in the serverless `.env` must match the `publicKey` of `/alg/<instance>/Token`. A change of the token key pair therefore needs a backend deploy and release and a serverless config change, deploy and release.

### Leftovers

The AlgoreaOps repository still contains `scripts/decrypt.sh`, `scripts/encrypt.sh` and steps that call them, from the time when secrets were stored as encrypted `*.enc` files in the config branches. No config branch contains such a file any more. Do not add one, and do not treat decryption as a step of any change.
