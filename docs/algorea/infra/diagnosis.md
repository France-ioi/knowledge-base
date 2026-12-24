---
title: Diagnosis
parent: Infra & Ops
nav_order: 40
permalink: /infra/diagnosis/
---

# Diagnosis

The page to open when an instance is already failing. Each symptom leads to the component, the place to look, and the next command.

The names used here (functions, rules, buckets) are defined in [Runtime]({{ site.baseurl }}{% link algorea/infra/runtime.md %}).

## Before anything else

1. **Find the instance.** The host name gives it: see the [instance table]({{ site.baseurl }}{% link algorea/infra/runtime.md %}#instances). Everything below uses `<instance>`, for example `fioi-prod`.
2. **Check what changed.** Open [AlgOps](https://static5.algorea.org/opsfrontend) and look at the row of the instance. A release made shortly before the failure is the first suspect.
3. **Roll back first when a release is the suspect.** Release the previous deployment again ([Rolling back]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#rolling-back)), then investigate. A migration that was already applied is not undone by a rollback.

The commands assume an AWS CLI profile for the environment of the instance. Set it once:

```bash
export AWS_PROFILE=<your profile for the dev or prod account>
export AWS_REGION=eu-west-3
```

Two commands serve almost every case.

Read the recent logs of a function:

```bash
aws logs tail /aws/lambda/alg-backend-<instance>-server --since 30m --follow
```

See which Lambda version is released, and when it was built (its description holds the full version and the deploy date):

```bash
aws lambda get-alias --function-name alg-backend-<instance>-server --name released
aws lambda get-function-configuration --function-name alg-backend-<instance>-server --qualifier released --query Description
```

## Use an agent to inspect backend logs

If the problem looks backend-related, use an agent with a strong reasoning model and AWS read access. Ask it to inspect CloudWatch Logs using the profile for the instance's account. Lambda sends logs there as it runs; very recent entries may take time to appear. The log groups are large, so start with one function and a short time window.

Give the agent this knowledge base and the relevant code repositories as references. Start with the [repository list]({{ site.baseurl }}{% link algorea/infra/infra.md %}#repositories). If the agent traces an error into the code, have it check the version that was running when the error occurred.

- **Where:** the instance name or host. Use `/aws/lambda/alg-backend-<instance>-server` for API requests or `/aws/lambda/alg-backend-<instance>-worker` for background jobs.
- **What:** the failing action or endpoint, actual error or status code, and request ID if available.
- **When:** the date and time with a time zone. Start a few minutes on either side of the failure and widen the window only if needed.

Example request:

> In `fioi-prod`, `/api/status` returned HTTP 503 on 2026-12-08 at 17:42 UTC. Check `/aws/lambda/alg-backend-fioi-prod-server` from 17:40 to 17:45 UTC. Report the matching errors with timestamps and request IDs where available, and distinguish what the logs show from likely causes.

## Symptoms

| Symptom | Component | Jump to |
|:--------|:----------|:--------|
| The site answers with a 5xx error, a blank text page, or an unexpected maintenance page | Load balancer, or the Lambda behind the failing path | [5xx on a host](#http-5xx) |
| The page loads but stays blank or unstyled | CDN assets | [Shell up, assets broken](#shell-up-assets-broken) |
| The app loads but every action fails | Backend server | [The API is failing](#the-api-is-failing) |
| Forum, notifications or live activity fail, the rest works | Serverless Lambda | [The serverless API is failing](#the-serverless-api-is-failing) |
| No live update; the app works after a reload | WebSocket | [WebSocket down](#websocket-down) |
| Scores or permissions are not updated, exports never finish, notifications do not arrive | Events and the backend worker | [Worker or events not moving](#worker-or-events-not-moving) |
| A deployment stays `deploying` or shows `error` in AlgOps | Deploy pipeline | [Deploy stuck or failed](#deploy-stuck-or-failed) |
| A migration job is red | Migration | [Migration failed](#migration-failed) |
| Users cannot log in | Login module, or the backend's link to it | [Login failed](#login-failed) |

A symptom that fits no row is a reason to add one, once it is understood.

## 5xx on a host {#http-5xx}

Find which path fails. The three apps are behind the same host.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://<host>/<lang>/
curl -sS -o /dev/null -w '%{http_code}\n' https://<host>/api/status
```

`<lang>` is a language of the instance, for example `en`. The instance's `build-config.yaml` lists them.

| Result | Meaning | Next |
|:-------|:--------|:-----|
| `/<lang>/` fails, `/api/status` answers | Frontend Lambda | `aws logs tail /aws/lambda/alg-frontend-<instance>-static-serve --since 30m` |
| `/api/status` fails | Backend server | [The API is failing](#the-api-is-failing) |
| Both fail with 502 or 503 | The `released` alias is missing, or the target group has no function registered | See the two checks below the table |
| A short text page instead of the app | No listener rule matched the host | The host is missing from `hosts` of the instance in Terraform, or DNS points at the wrong load balancer |
| The maintenance page | `maintenance.enabled` is `true` for the instance | Set it to `false` and apply. See [Applying Terraform]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#applying-terraform). |
| 404 "No content for language" | The language in the path is not in `languages` of the frontend `build-config.yaml` | Fix the config branch, deploy, release |

A page that loads and still shows an English sentence is a string from that version, not this 404. See [Frontend translations]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#frontend-translations).

For a 502 or 503 on every path, check the alias and the target group of each app:

```bash
aws lambda get-alias --function-name alg-frontend-<instance>-static-serve --name released
aws elbv2 describe-target-groups --names alg-frontend-<instance> --query 'TargetGroups[0].TargetGroupArn' --output text
aws elbv2 describe-target-health --target-group-arn <the ARN printed above>
```

- No alias: release a deployment of that app in AlgOps.
- The alias exists and the target group lists no target: the registration of the `released` alias was removed. Terraform creates the target group but not this registration, so `terraform apply` does not repair it. Register the alias again:

  ```bash
  aws lambda add-permission --function-name alg-frontend-<instance>-static-serve --qualifier released \
    --statement-id alb-invoke --action lambda:InvokeFunction \
    --principal elasticloadbalancing.amazonaws.com --source-arn <the target group ARN>
  aws elbv2 register-targets --target-group-arn <the target group ARN> \
    --targets Id=<the AliasArn printed by get-alias>
  ```

  The first command fails with a conflict when the permission is still there. That is harmless.

In prod, the load balancer writes access logs to `s3://alg-ops/logs/`. They show the status code and the target of each request when the Lambda logs show nothing.

## Shell up, assets broken

The HTML arrives from the frontend Lambda, and its scripts and styles come from the CDN. Open the page source, copy the URL of one script, and request it.

```bash
curl -sI https://static5.algorea.org/frontend/releases/v<version>/<lang>/index.html
```

| Result | Meaning | Next |
|:-------|:--------|:-----|
| 403 or 404 for the files of the version | The version was released before its tag CI finished, or the upload failed | Roll back. Then check the tag pipeline of AlgoreaFrontend on CircleCI (job `deploy-version`). |
| Version files fine, a logo or favicon missing | Custom assets | Check the file under `src/assets/` of the `frontend_<instance>` branch and `customAssetPath`. They are copied at deploy. |
| Files fine, JavaScript error at startup | A bad `config.js` | Compare the released deployment's config commit with the previous one. Errors are also reported to Sentry. |

## The API is failing

```bash
aws logs tail /aws/lambda/alg-backend-<instance>-server --since 30m --follow
```

| What the logs or the browser show | Meaning | Next |
|:----------------------------------|:--------|:-----|
| Database connection errors | The database is unreachable or the credentials are wrong | Check the Aurora cluster in the RDS console. Compare with `/alg/<instance>/Database`. A changed parameter needs a [deploy and release]({{ site.baseurl }}{% link algorea/infra/configuration.md %}#secrets). |
| HTTP 408 on some requests | A query passed the time limit (`ALGOREA_SERVER__MAXSELECTEXECUTIONTIME`) | The database is slow or one query is. Look at the database load in the RDS console. |
| 502 or 503 under load, logs otherwise normal | The server reached its 40 concurrent executions, or requests pass the 21 s timeout | CloudWatch metrics of the function: `Throttles`, `Duration`, `ConcurrentExecutions` |
| Errors mentioning an unknown column or table | The released version expects a migration that was not applied, or the reverse | [Migrate]({{ site.baseurl }}{% link algorea/infra/shipping.md %}#migrate), or roll back the release |
| The function fails at start | A bad or missing configuration value | Compare the config commit of the released deployment with the previous one |

The backend's own notes on running in Lambda are in [Running on AWS Lambda]({{ site.baseurl }}{% link algorea/backend/lambda.md %}).

## The serverless API is failing

```bash
aws logs tail /aws/lambda/alg-serverless-<instance>-server --since 30m --follow
```

| What the logs show | Meaning | Next |
|:-------------------|:--------|:-----|
| Token verification errors on every request | `BACKEND_PUBLIC_KEY` in the `serverless_<instance>` branch does not match the backend's key pair | Fix the config branch, deploy, release |
| `ResourceNotFoundException` on a table | A table the version needs does not exist | Deploy the version again. Tables are created by the deploy. |
| `AccessDenied` on DynamoDB, S3 or EventBridge | The function's role lacks a permission the version needs | Same: permissions are set by the deploy of that version |

## WebSocket down

The frontend opens a WebSocket to the URL in `slsWsUrl`. The API Gateway named `alg-sls-<instance>` passes each message to the `released` alias of the serverless Lambda.

1. Compare `slsWsUrl` in the instance's `config.js` with the Terraform output for the instance.

   ```bash
   cd terraform/environments/prod && terraform output
   ```

2. Read the serverless logs while reloading the app. A connection attempt appears as a `CONNECT` event.

   ```bash
   aws logs tail /aws/lambda/alg-serverless-<instance>-server --since 10m --follow
   ```

3. If connections succeed and pushes fail, check `APIGW_ENDPOINT` in the `serverless_<instance>` branch. It must be the endpoint of the same API and stage.

No `CONNECT` event at all means the request does not reach the function: wrong URL, or the API's routes do not point at the `released` alias.

## Worker or events not moving

Three symptoms share this chain, each through its own rule:

| Symptom | Event | Rule |
|:--------|:------|:-----|
| Scores or permissions not updated | `propagation_requested` | `backend-propagation-requested-<instance>`, to the backend worker |
| Notifications, forum, live activity or unlock announcements not updated | `submission_created`, `grade_saved`, `items_unlocked`, `thread_status_changed` | `backend-events-for-sls-<instance>`, to the serverless Lambda |
| Exports never finish | `group_results_export_requested`, then `group_results_export_completed` | `sls-group-results-export-requested-<instance>`, then `backend-events-for-sls-<instance>` |

Follow the chain in order and stop at the first step that fails. The queue and the bridge are shared by every instance of the environment. When a single instance is affected, they are probably fine: start at step 3.

1. **Does the backend emit events?** Look for dispatch errors in the server logs. The queue is set by `ALGOREA_EVENT__SQS__QUEUEURL` in the `backend_<instance>` branch, and `ALGOREA_EVENT__DISPATCHER` must be `sqs`.

2. **Is the queue draining?** A growing number of messages means the bridge is not consuming.

   ```bash
   QUEUE_URL=$(aws sqs get-queue-url --queue-name algorea --query QueueUrl --output text)
   aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
   ```

   The bridge is the `sqs2eventbridge` Lambda. Find its log group with `aws logs describe-log-groups --log-group-name-prefix /aws/lambda/sqs2eventbridge`.

3. **Is the rule there and enabled?** List the rules of the bus and find the rule of the instance.

   ```bash
   aws events list-rules --event-bus-name algorea --query 'Rules[].[Name,State]' --output table
   ```

4. **Does the target run?** Read the worker logs, or the serverless logs for events going to the serverless app.

   ```bash
   aws logs tail /aws/lambda/alg-backend-<instance>-worker --since 1h
   ```

   A rule invokes the `released` alias. If the worker has no `released` alias, nothing runs. Release the backend in AlgOps to create it.

To run a propagation by hand, invoke the worker with the payload the rule sends:

```bash
aws lambda invoke --function-name alg-backend-<instance>-worker --qualifier released \
  --cli-binary-format raw-in-base64-out --payload '{"command":"propagation --max-duration=900s"}' /dev/stdout
```

A propagation that runs and never catches up is a backend matter, not an infrastructure one. See [Propagations]({{ site.baseurl }}{% link algorea/backend/propagations.md %}).

An export that never finishes follows the same chain in both directions. See [Group Results Export]({{ site.baseurl }}{% link algorea/exports/group-results-export.md %}).

## Deploy stuck or failed

Open the deployment in its AlgOps cell. A failed one shows `error` with the URL of the CircleCI job and the end of its log. All deploy jobs are in the `France-ioi/AlgoreaOps` project on CircleCI, on the branch `v3`.

| Log shows | Meaning | Next |
|:----------|:--------|:-----|
| A 404 while downloading `index.html` from the CDN (frontend) or the binary from GitHub (backend) | The version was not `ready` | Wait for the tag CI of the app to finish, then deploy again |
| `Remote branch ... not found` | No config branch `<app>_<instance>` | Check the instance name and the branch in AlgoreaConfigs |
| A CloudFormation error | The stack of the instance could not be updated | Open the stack `alg-<app>-<instance>` in the CloudFormation console and read its events |
| An unresolved `ssm` variable (backend) | A parameter under `/alg/<instance>/` is missing or not readable | Check the three [parameters]({{ site.baseurl }}{% link algorea/infra/configuration.md %}#secrets) |
| "Already deployed — nothing changed" | Not a failure. The same version, config commit and scripts are already deployed. | Release the existing deployment. If the goal was to apply a changed Parameter Store value, push a commit to the config branch first: see [Secrets]({{ site.baseurl }}{% link algorea/infra/configuration.md %}#secrets). |

A deployment that stays `deploying` long after its CircleCI job has ended means the job died without reporting. Find the job among the recent pipelines of the project, read why it stopped, then start the deploy again. Starting again is safe: if the first job did finish, the second finds the deployment and stops with an "already deployed" message.

A failed deploy does not move the `released` alias. It may already have copied the custom assets of a frontend, or changed the CloudFormation stack, before failing.

## Migration failed

Open the job from **View running migration** in AlgOps, or find it in the `France-ioi/AlgoreaOps` project on CircleCI.

| Log shows | Meaning | Next |
|:----------|:--------|:-----|
| A connection timeout to the database | The CircleCI job cannot reach the database | The network prerequisite is described at the top of `scripts/backend-migrate.sh` in AlgoreaOps |
| An access-denied error from MySQL | Wrong admin credentials | `adminUser` and `adminPasswd` in `/alg/<instance>/Database` |
| An SQL error in one migration | The migration does not fit the data of this instance | The migrations before the failing one stay applied. MySQL does not roll back schema statements, so the failing one may be partly applied: check the schema before running again. Fix in AlgoreaBackend and ship a new version. |

Undo is available from the same AlgOps box and reverts one migration per run. How applied migrations are tracked is in [Database Migrations]({{ site.baseurl }}{% link algorea/backend/migrations.md %}).

## Login failed

Authentication is done by the login module, an OAuth server outside this platform. The frontend sends the user to `oauthServerUrl` (in `config.js`). The backend then exchanges the code using `/alg/<instance>/Auth`.

| Observation | Meaning | Next |
|:------------|:--------|:-----|
| The login page itself does not load | The login module is down | Outside this platform. Contact its operators. |
| The user comes back from the login page and the app shows an error | The backend cannot exchange the code | Backend server logs. Check `loginModuleURL`, `clientID`, `clientSecret` in `/alg/<instance>/Auth`. |
| The login page refuses the redirect | The client id or the redirect address is not registered in the login module for this host | `oauthClientId` in `config.js`, and the client's settings in the login module |

How the login works is in [Login Workflows]({{ site.baseurl }}{% link algorea/auth/login-workflow.md %}). The login module's code is in the [login-module repository](https://github.com/France-ioi/login-module).
