---
title: Infra & Ops
parent: Algorea Platform
nav_order: 240
has_children: true
permalink: /infra/
---

# Infra & Ops

The operator manual for the Algorea platform: what runs where, how a change reaches production, and where to look when something fails.

It describes the platform as of **November 2026**. It is a living manual: a change that alters the runtime, a change path, or a diagnosis step updates the matching page in the same pull request.

## Who this is for

A technical operator who knows the France-IOI business and has to act without the usual maintainer: find the cause of an infrastructure problem, or take a small change all the way to production. The pages are written to be used with a coding agent that has the five repositories checked out.

## What the manual covers

Four jobs, and nothing broader:

| Job | Start here |
|:----|:-----------|
| Change the configuration of one instance | [Configuration]({{ site.baseurl }}{% link algorea/infra/configuration.md %}) |
| Ship a small fix in the frontend, the backend, or the serverless app | [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}) |
| Change the infrastructure along an existing pattern (a host, a maintenance page, an event rule) | [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#changing-algoreaops) |
| Find out why an instance is failing | [Diagnosis]({{ site.baseurl }}{% link algorea/infra/diagnosis.md %}) |

[Runtime]({{ site.baseurl }}{% link algorea/infra/runtime.md %}) is the map the other three pages refer to.

Out of scope: creating an AWS account or a new service, redesigning the database schema, and the beOI deployment (it is named once in the instance table and not described).

## Vocabulary

These six words are used with one meaning across the manual.

| Word | Meaning |
|:-----|:--------|
| **Environment** | `dev` or `prod`. Each is one AWS account. |
| **Instance** | One customer deployment of Algorea, with its own public hosts: `fioi-prod`, `tez-prod`, `pbl-prod`, `thy-prod`, `dev`. Several instances share the prod environment. |
| **Version** | A tagged revision of an app (`v2.67.0`), cut as a major, minor, or patch. |
| **Deploy** | A version published for one instance and ready to be made live. It does not serve traffic yet. |
| **Release** | The one version of an app that is serving one instance. |
| **Migration** | A database schema change applied to one instance's backend database. |

Three things to keep apart:

- AlgOps and the deploy pipeline label the instance name `env` or `stage`. `fioi-prod` is an instance in the prod environment, not a separate AWS account.
- `dev` names both the dev environment and the instance AlgOps manages in it.
- AWS and the tools use "version" and "release" for other things too (a Lambda version, a GitHub release). [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}) says which is which.

## Repositories

All five are under the `France-ioi` GitHub organisation.

| Repository | Owns | Read first |
|:-----------|:-----|:-----------|
| [AlgoreaFrontend](https://github.com/France-ioi/AlgoreaFrontend) | The Angular single-page app | `AGENTS.md`, `docs/architecture/ARCHITECTURE.md` |
| [AlgoreaBackend](https://github.com/France-ioi/AlgoreaBackend) | The Go API, the database schema and its migrations | `AGENTS.md`, `ARCHITECTURE.md` |
| [AlgoreaServerless](https://github.com/France-ioi/AlgoreaServerless) | Forum, notifications, live activity, exports, WebSocket | `AGENTS.md`, `ARCHITECTURE.md` |
| [AlgoreaOps](https://github.com/France-ioi/AlgoreaOps) | Terraform, the deploy pipeline and its scripts, the AlgOps dashboard | `README.md`, `terraform/README.md` |
| [AlgoreaConfigs](https://github.com/France-ioi/AlgoreaConfigs) | The configuration of each app for each instance, one branch each | `README.md` |

This manual holds what no single repository can say: which component runs where, which repository owns which kind of change, and the order of the steps across repositories. Folder layouts, code patterns and HTTP contracts stay in the repositories. Business rules (items, groups, permissions) are in the other pages of the [Algorea Platform]({{ site.baseurl }}{% link algorea/index.md %}) section.

## Access you may need

| Access | Used for |
|:-------|:---------|
| AWS access to the algorea dev and prod accounts, region `eu-west-3` | Reading logs, Terraform plan and apply |
| An AlgOps account in the `operator` group (cognito algorea prod account) | Deploy, release, migration ([AlgOps](https://static5.algorea.org/opsfrontend)) |
| Read access to the `France-ioi` projects on CircleCI | Following a deploy or a migration job |

An existing operator grants each of them. An AlgOps account in the `viewer` group can see versions and deployments and cannot change anything.

No secret is written in this manual. Where a step needs one, the page names the store that holds it.

## Beyond the basic service list

The platform is mostly Lambda functions behind one load balancer, with a database, a CDN and an event bus. Four things do not follow from that description and are documented because one of the four jobs depends on them:

- **AlgOps is the control plane.** Deploys, releases and migrations are started from the AlgOps dashboard, not from a laptop and not by merging. See [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}).
- **Secrets live in the AWS Parameter Store** under `/alg/<instance>/`, and the backend reads them at deploy time. See [Configuration]({{ site.baseurl }}{% link algorea/infra/configuration.md %}#secrets).
- **A frontend deploy publishes custom assets at once**, before the release. See [Configuration]({{ site.baseurl }}{% link algorea/infra/configuration.md %}#what-a-frontend-deploy-changes-and-when).
- **AlgoreaOps deploys from the `v3` branch**, and a push to it has side effects. See [Shipping a change]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#changing-algoreaops).
