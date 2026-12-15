# Veracode Security Pipeline for CircleCI

Pipeline file: [`config.yml`](./config.yml). Copy it to `.circleci/config.yml` in your repository.

**Supported technologies**: anything the [Veracode CLI autopackager](https://docs.veracode.com/r/About_auto_packaging) supports. The default image is `cimg/openjdk:17.0` (Java, Maven, Gradle); change it if your project needs a different toolchain.

---

## Scanning Strategy

| Trigger | Workflow | Veracode Product | Gate |
|---------|----------|------------------|------|
| Push to the default branch (merge) | `veracode-default-branch` | Policy Scan | Platform policy |
| Push to any other branch | `veracode-branch` | Pipeline Scan | Fails on any flaw |
| Pull request to the default branch | `veracode-pull-request` | Pipeline Scan | `Veracode Recommended Very High` policy |
| All of the above | (same workflow) | IaC scan (Veracode CLI) | Non-blocking |
| All of the above | (same workflow) | Agent-Based SCA | Non-blocking |

Policy Scans run only on pushes to the default branch, which is what a merge produces, so the platform only records what reached it. Branch and pull request scans use Pipeline Scan, which is not stored on the platform.

Pipeline Scan exit codes ([docs](https://docs.veracode.com/r/Pipeline_Scan_Status_Codes)): `0` no flaws, `1-200` number of flaws that matched the criteria, `253-255` timeout or error. Any non-zero code fails the job.

### Support by CircleCI integration

How the project is connected decides which events can start a pipeline. Check the organization slug under **Org > Overview**: `circleci/<UUID>` is the GitHub App, `github/<org>` or `bitbucket/<org>` is OAuth.

| Integration | Default branch push | Other branch push | Pull request to default branch |
|-------------|---------------------|-------------------|--------------------------------|
| GitHub App, GitHub Enterprise Server | Policy Scan | Pipeline Scan, any flaw fails | Separate pipeline with the policy gate, after you [add the trigger](#pull-request-trigger-github-app) |
| GitHub OAuth, Bitbucket Cloud | Policy Scan | Pipeline Scan, any flaw fails; **policy gate if the branch has an open pull request** | No separate pipeline (see below) |
| GitLab | Policy Scan | Pipeline Scan, any flaw fails | Not detected |

GitHub OAuth and Bitbucket Cloud projects only start pipelines on pushes, so there is no pull request pipeline. Instead, the branch pipeline uses the policy gate when CircleCI reports an open pull request for the branch (`CIRCLE_PULL_REQUEST`). Two differences from the other platforms: the pull request's target branch is not checked, and a pull request opened after the last push gets the gate on the next push.

---

## Pipeline Structure

```text
pipeline.git.branch.is_default and not a pull request event
  veracode-default-branch:  package (IaC + autopackager) -> policy-scan
                            sca

not default branch and not a pull request event
  veracode-branch:          package (IaC + autopackager) -> pipeline-scan (gate: branch)
                            sca

not default branch and a GitHub App pull request event
  veracode-pull-request:    package-pr (IaC + autopackager) -> pipeline-scan-pr (gate: pull-request)
                            sca-pr
```

Each pipeline runs exactly one workflow. `pipeline.git.branch.is_default` is a [pipeline value](https://circleci.com/docs/reference/variables/#pipeline-values) set by CircleCI, so the config needs no branch names. Each workflow has its own [workspace](https://circleci.com/docs/guides/orchestrate/workspaces/), which is why each runs `package`. Jobs without tag filters [never run for tags](https://circleci.com/docs/guides/orchestrate/workflows/#executing-workflows-for-a-git-tag), so tag pushes scan nothing.

The conditions check `pipeline.integration_source` before `pipeline.event.name`. `and`/`or` short-circuit, so integrations that don't set `pipeline.event.name` (GitLab, CircleCI Server) never read it.

---

## Pull Request Trigger (GitHub App)

A new GitHub App project has one trigger, **All pushes**. Keep it: it runs the default branch and branch workflows. Add a second trigger that starts a pipeline when a pull request into the default branch is opened, reopened or gets new commits, the same events as the GitHub Actions `pull_request` trigger.

The CircleCI UI presets cannot filter on the target branch, so create the trigger with a [custom rule](https://circleci.com/docs/guides/orchestrate/custom-trigger-rules/) through the API, once per project:

1. Create a personal API token with **Write** access: **User Settings > Personal API Tokens > Create New Token**. Export it as `CIRCLE_TOKEN`.
2. Copy the pipeline definition ID: **Project Settings > Project Setup**, next to the pipeline ([how to find IDs](https://circleci.com/docs/guides/toolkit/how-to-find-ids/#find-a-pipeline-definition-id)).
3. Get the repository ID: `gh api /repos/<org>/<repo> --jq .id`.
4. Create the trigger (for GitHub Enterprise Server, use `"provider": "github_server"`):

```bash
curl --request POST https://circleci.com/api/v3/triggers \
  --header "Authorization: Bearer $CIRCLE_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
    "data": {
      "attributes": {
        "is_disabled": false,
        "event": {
          "type": "vcs",
          "vcs": {
            "provider": "github_app",
            "repo_id": "<repository-id>",
            "repo_full_name": "<org>/<repo>"
          },
          "filter": {
            "rules": [
              {
                "event_type": "pull_request",
                "event_ref": "pr_head_ref",
                "rule": "(event.action == \"opened\" or event.action == \"synchronize\" or event.action == \"reopened\") and event.pull_request.base.ref == event.repository.default_branch"
              }
            ]
          }
        }
      },
      "references": {
        "pipeline": {"id": "<pipeline-definition-id>"}
      }
    }
  }'
```

A `201` response returns the trigger and its `id`. Read it back with `GET https://circleci.com/api/v3/triggers/<trigger-id>`.

- `event.repository.default_branch` comes from the event, so no branch name is hard-coded.
- `pr_head_ref` runs the pipeline on the pull request branch, which is what the Pipeline Scan should test.
- Merges are covered by **All pushes**: merging pushes to the default branch and starts the Policy Scan. The rule leaves out `closed`, so a merge doesn't start a second pipeline.
- Without this trigger, GitHub App projects still get the default branch and branch scans, but no policy gate on pull requests.

---

## Environment Variables

**Project Settings > Environment Variables**

| Variable | Required | Description |
|----------|----------|-------------|
| `VERACODE_API_ID` | Yes | Veracode API ID |
| `VERACODE_API_KEY` | Yes | Veracode API Key |
| `SRCCLR_API_TOKEN` | For SCA | Agent-based SCA token. SCA is skipped if unset |
| `VERACODE_APP_NAME` | No | Application profile name. Defaults to `$CIRCLE_PROJECT_USERNAME/$CIRCLE_PROJECT_REPONAME` (`org/repo`) |
| `VERACODE_BUSINESS_CRITICALITY` | No | `VeryHigh`, `High`, `Medium`, `Low`, `VeryLow`. Used only when the profile is created. Defaults to `VeryHigh` |

CircleCI masks project environment variables in job output. To share the credentials across projects, put them in a [context](https://circleci.com/docs/guides/security/contexts/) instead and add `context: <name>` to every job under `workflows:`.

API credentials: [Generate API credentials](https://docs.veracode.com/r/t_create_api_creds). SCA token: [Create an SCA agent](https://docs.veracode.com/r/t_sc_cli_agent).

---

## Job Details

### package

1. Checks out the code.
2. Installs the Veracode CLI into `~/veracode-cli`, outside the checkout, so the CLI binary is not scanned.
3. Runs the IaC scan (below).
4. Runs `veracode package --source . --output verascan --trust`.
5. Writes every `.war`, `.jar`, `.ear`, `.zip`, `.apk`, `.ipa` (the [autopackager output types](https://docs.veracode.com/r/About_auto_packaging)) to `artifact_list.txt` and fails if none exist.
6. Persists `verascan/` and `artifact_list.txt` to the workspace.

### IaC scan

Runs inside `package`, right after the CLI is installed, so it scans the checked-out files rather than a build output:

```bash
veracode scan --source . --type directory --format table
```

This is the Veracode CLI [container, IaC, and secrets scan](https://docs.veracode.com/r/veracode_scan) pointed at the working directory. It authenticates with `VERACODE_API_KEY_ID` and `VERACODE_API_KEY_SECRET`, derived from the existing variables. A non-zero exit is reported in the log and does not fail the job. Remove the `|| echo ...` line to make it blocking.

### sca

Runs `sca-downloads.veracode.com/ci.sh scan --recursive --update-advisor`. Skipped with a message when `SRCCLR_API_TOKEN` is unset. CircleCI has no "allowed to fail" job status, so a non-zero exit is reported in the log and the job stays green. Remove the `|| echo ...` line to enforce SCA policy.

### pipeline-scan

1. **Check Veracode Credentials**: fails if the credentials are missing, except on a pull request from a fork (`CIRCLE_PR_NUMBER` is set), where it ends the job successfully with `circleci-agent step halt`, because CircleCI does not pass secrets to fork builds.
2. Downloads `pipeline-scan.jar`.
3. Scans each artifact in `artifact_list.txt` separately, keeps going after a failure, then fails the job if any artifact failed.

The `gate` job parameter picks the fail criteria:

| Workflow | `gate` | Condition | Result |
|----------|--------|-----------|--------|
| `veracode-pull-request` | `pull-request` | Always | `--policy_name "$PR_GATE_POLICY"`: only policy-violating flaws fail the job |
| `veracode-branch` | `branch` | GitHub App, or no open pull request | No criteria: any flaw fails the job |
| `veracode-branch` | `branch` | GitHub OAuth or Bitbucket Cloud with `CIRCLE_PULL_REQUEST` set | `--policy_name "$PR_GATE_POLICY"` |

`no_output_timeout: 60m` keeps CircleCI's default 10-minute silence limit from killing a long scan. Results are stored as job artifacts under `pipeline-scan-results/` (`<n>_<artifact>_results.json`, plus `filtered_results.json` for the policy gate), even when the scan fails.

### policy-scan

Downloads the latest [Veracode Java API Wrapper](https://docs.veracode.com/r/c_about_wrappers) jar from Maven Central and runs `UploadAndScan` on the whole `verascan/` folder, so all modules land in one build.

| Parameter | Value |
|-----------|-------|
| `-appname` | `VERACODE_APP_NAME` or `org/repo` |
| `-createprofile` | `true` |
| `-criticality` | `VERACODE_BUSINESS_CRITICALITY` or `VeryHigh`. [Required with `-createprofile`](https://docs.veracode.com/r/r_uploadandscan) |
| `-filepath` | `verascan` |
| `-version` | `<branch>-<pipeline number>-<job number>` (unique on reruns) |

The job ends when the upload is accepted. Results appear in the Veracode Platform when the scan completes.

---

## Behavior Notes

- **Duplicate runs (GitHub App)**: a push to a branch with an open pull request starts two pipelines, a branch pipeline (any flaw fails) and a pull request pipeline (policy gate), like the GitHub Actions example. The pull request jobs are named `package-pr`, `sca-pr` and `pipeline-scan-pr` so their commit statuses don't overwrite the branch pipeline's.
- **Merge gate**: CircleCI reports one [commit status per job](https://circleci.com/docs/guides/integration/status-updates/). In GitHub branch protection, require `ci/circleci: pipeline-scan-pr` (GitHub App) or `ci/circleci: pipeline-scan` (GitHub OAuth). Bitbucket Cloud's successful-build merge check counts every build on the commit.
- **Default branch**: detected by CircleCI. CircleCI Server needs 4.7 or later for `pipeline.git.branch.is_default`.
- **Manual and scheduled runs**: **Trigger Pipeline** in the web app, API calls and schedules follow the branch they run on: Policy Scan on the default branch, branch Pipeline Scan elsewhere.
- **Other pull request triggers**: pull request pipelines that run on the default branch (for example the **PR merged or closed** preset, which runs on the base branch) start no workflow, so a merge never runs two Policy Scans.
- **Fork pull requests**: they never trigger GitHub App pipelines. GitHub OAuth and Bitbucket Cloud build them only when **Project Settings > Advanced > Build forked pull requests** is on, and withhold secrets unless **Pass secrets to builds from forked pull requests** is on. Leave that off: it would hand your Veracode credentials to code from any fork. Forks then get no Pipeline Scan.
- **Redundant runs**: with **Project Settings > Advanced > Auto-cancel redundant workflows** on, a newer push cancels older runs on the same branch. CircleCI never auto-cancels on the default branch, so policy uploads are not cancelled.
- **Only build pull requests** (GitHub OAuth, Bitbucket Cloud): with this setting on (**Project Settings > Advanced**), non-default branches run only while they have an open pull request, so every Pipeline Scan uses the policy gate.

---

## Customization

**Change the PR gate policy**: edit `PR_GATE_POLICY` under the `pipeline-scan` job's `environment:`. For a custom policy, download it with `--request_policy` and pass `--policy_file` instead ([parameters](https://docs.veracode.com/r/r_pipeline_scan_commands)).

**Relax the branch gate**: add arguments in the `else` branch of the gate block, for example:

```bash
GATE_ARGS=(--fail_on_severity "Very High, High")
```

**Skip draft pull requests (GitHub App)**: add `and event.pull_request.draft == false` to the trigger rule.

**Scan only pull requests, not every branch push (GitHub App)**: replace the **All pushes** trigger with the **Pushes to default branch** preset. Branch pushes then run nothing, and pull requests still get the policy gate.

**Limit which branches are scanned**: add a condition to the `veracode-branch` workflow, for example `and pipeline.git.branch starts-with "feature/"` ([expressions](https://circleci.com/docs/reference/expressions-reference/)).

**Change the toolchain**: replace `cimg/openjdk:17.0` under `executors:` with an image that has your build tools (for example `cimg/openjdk:17.0-node` for Java plus Node.js), or build in `package` before the autopackager and write your artifact paths to `artifact_list.txt`.

---

## Troubleshooting

| Symptom | Check |
|---------|-------|
| `No packaged artifacts found` | The image lacks your build toolchain. Run `veracode package --source . --output verascan --trust` locally, change `image:` or add a build step. |
| `Set VERACODE_API_ID and VERACODE_API_KEY` | Variables missing or misspelled in **Project Settings > Environment Variables**, or set in a context that the job does not use. |
| `error validating API credentials` in the IaC step | Invalid credentials. The step is non-blocking, so it stays green; check the log. |
| GitHub App: no pipeline when a pull request opens | The pull request trigger is missing or disabled. List triggers with `GET /api/v3/triggers?filter[project_id]=<project-id>`. |
| GitHub App: pull request pipeline runs but no workflow | The trigger uses `pr_base_ref`. Use `pr_head_ref`. |
| Trigger API returns `400` | A `pull_request` rule must reference `event.action`, and each `"` inside the rule must be escaped as `\"` in the JSON body. |
| GitHub OAuth / Bitbucket: branch with an open pull request scanned with "fail on any flaw" | The pull request was opened after the last push. Push a new commit. |
| Pipeline Scan exits `255` | Invalid credentials, network block to `api.veracode.com`, or unsupported artifact. |
| Pipeline Scan exits `254` | Scan exceeded the default 60-minute limit (the maximum). Split the artifact or exclude modules. |
| Pipeline Scan exits `253` | Scan exceeded your `--timeout` value. Raise it (max 60). |
| `Too long with no output` | Raise `no_output_timeout` on the step that was killed. |
| `UploadAndScan` rejected | A previous scan for the profile may still be running. Wait for it or cancel it in the Platform. Verify the API user can create profiles and upload. |
| No pipeline on a tag push | Expected: jobs have no tag filters. |

---

## Resources

- [CircleCI: pipeline values and environment variables](https://circleci.com/docs/reference/variables/)
- [CircleCI: GitHub trigger event options](https://circleci.com/docs/guides/orchestrate/github-trigger-event-options/)
- [CircleCI: custom trigger rules](https://circleci.com/docs/guides/orchestrate/custom-trigger-rules/)
- [CircleCI: workflows](https://circleci.com/docs/guides/orchestrate/workflows/)
- [CircleCI: pull request build settings](https://circleci.com/docs/guides/integration/pull-request-build-settings/)
- [Pipeline Scan parameters](https://docs.veracode.com/r/r_pipeline_scan_commands)
- [Pipeline Scan status codes](https://docs.veracode.com/r/Pipeline_Scan_Status_Codes)
- [Veracode CLI](https://docs.veracode.com/r/Install_the_Veracode_CLI)
- [Java API Wrapper](https://docs.veracode.com/r/c_about_wrappers)
- [SCA CI script](https://docs.veracode.com/r/c_sc_ci_script)
