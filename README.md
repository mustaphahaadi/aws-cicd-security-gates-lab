# Lab: fix a CI/CD pipeline that failed security review

[![pipeline](https://github.com/mustaphahaadi/aws-cicd-security-gates-lab/actions/workflows/pipeline.yml/badge.svg)](https://github.com/mustaphahaadi/aws-cicd-security-gates-lab/actions/workflows/pipeline.yml)

The badge is red on purpose. Your job is to turn it green.

## The scenario

A colleague built this GitHub Actions pipeline to ship a container to Amazon
ECS. It builds, it scans, it deploys. Then the security team reviewed it and
sent it back with ten findings: stored keys, gates that cannot fail, and roles
that trust too much.

Fix all ten. You do not need an AWS account or Docker: the checker reads the
workflow and tests the IAM policies against a mocked provider.

```
make verify
```

It runs two checkers. The first ends with `10 of 15 policy checks failed.` and
the second with `Failure! 5 passed, 2 failed.` You are done when they read
`All 15 policy checks passed.` and `Success! 7 passed, 0 failed.` Every failing
check prints one line saying what the reviewer expects.

`make verify` stops at the first checker that fails. To see the IAM results
before the workflow is fixed, run `make verify-infra`.

## Setup

1. Fork this repository and clone your fork.
2. Install Python 3.13, [Terraform](https://developer.hashicorp.com/terraform/install)
   1.10 or newer (or OpenTofu, then use `TF=tofu`) and GNU Make.
3. Run `make verify` and read the failures.

GitHub Actions runs the same checks on every push, so your fork's badge shows
your progress.

## Tasks

Work in order. Change only the files named in each task, and do not edit
anything under `scripts/tests/` or `infra/tests/`.

### Task 1: identity (3 findings)

File: `.github/workflows/pipeline.yml`

> "There are long-lived AWS access keys in the repository secrets. Every job
> gets a token that can write to the repository. And anything that can run the
> deploy job can deploy: nothing ties it to a protected environment."

<details><summary>Hint</summary>

GitHub Actions can request a short-lived OIDC token when a job has
`id-token: write`, and `aws-actions/configure-aws-credentials` can exchange it
for a role with `role-to-assume`. The repository already has variables for the
role ARNs (`vars.AWS_BUILD_ROLE_ARN`, `vars.AWS_DEPLOY_ROLE_ARN`). Start the
workflow's permissions from `contents: read` and add only what a job needs.
The deploy job is missing an `environment`.

</details>

### Task 2: gates (3 findings)

Files: `.github/workflows/pipeline.yml`, `scripts/scan.sh`

> "The image is built before two of the three checks have finished. The image
> scan is allowed to fail without stopping anything. And even when it runs, the
> scanner always reports success."

<details><summary>Hint</summary>

Look at the image job's `needs`, at any `continue-on-error`, and at the exit
code the scanner is told to use when it finds something.

</details>

### Task 3: supply chain (2 findings)

Files: `.github/workflows/pipeline.yml`, `app/Dockerfile`

> "Every third-party action is referenced by a tag that its owner can move to
> different code tomorrow. The base image is the same story."

<details><summary>Hint</summary>

Pin actions to the full 40-character commit SHA of the release, and keep the
tag as a trailing comment for readers. `gh api repos/OWNER/REPO/git/ref/tags/TAG`
shows the SHA a tag points to (for an annotated tag, follow it once more with
`gh api repos/OWNER/REPO/git/tags/SHA`). For the image,
`docker buildx imagetools inspect python:3.13-slim` prints its digest; use
`image@sha256:...` on both `FROM` lines.

</details>

### Task 4: AWS trust and permissions (2 findings)

File: `infra/main.tf`

> "Any branch, tag or pull request in the repository can assume the build
> role. And the deploy role can hand any IAM role in the account to a task."

<details><summary>Hint</summary>

The token's subject for a branch build is
`repo:<owner>/<name>:ref:refs/heads/<branch>`. Match it exactly with
`StringEquals`. For `iam:PassRole`, the two task roles the service uses are
already looked up at the top of the file.

</details>

## Going further (needs Docker)

`make test` runs the unit tests and the rollback script tests. `make scan`
runs the real security gates against the code and the image. Once task 2 is
fixed, try pinning a dependency in `app/requirements.txt` to an old version
and watch the gate stop it.

## Solution

The `solution` branch fixes one task per commit, and each commit message
explains why the change matters. Try every task before you look.

```
git log --oneline main..origin/solution
git diff main origin/solution
```

The complete project, with diagrams of the pipeline, the trust model and the
rollback design, is
[aws-cicd-security-gates](https://github.com/mustaphahaadi/aws-cicd-security-gates).
