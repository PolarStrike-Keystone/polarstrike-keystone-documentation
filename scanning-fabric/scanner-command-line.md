---
description: "Every command, option, variable, setting and exit code of the Keystone Scanner, the project file, and complete examples for GitHub Actions, GitLab CI and Jenkins."
tags: [Keystone, Scanning Fabric, Reference, CI]
publishedAt: "2026-12-24"
updatedAt: "2026-12-24"
---

# Keystone Scanner command line

What you can tell `keystone-scanner`, and what it answers. To install it and run the first scan, see [Install the Keystone Scanner](install-the-scanner.md).

| You want to | Read |
| --- | --- |
| Know the commands and options | [Commands](#commands) |
| Do the same without options | [Variables](#variables) |
| Keep settings beside your code | [The project file](#the-project-file) |
| Know when it scans and when it does not | [One scan for the same source](#one-scan-for-the-same-source) |
| Use it in GitHub Actions, GitLab CI or Jenkins | [Examples for pipelines](#examples-for-pipelines) |
| Let a pipeline decide | [Exit codes](#exit-codes) |

## Commands

| Command | What it does |
| --- | --- |
| `scan [folder]` | Scans the folder, sends the result, waits for the decision and shows the findings |
| `doctor [folder]` | Checks the folder, Git, the address, the certificate, the API key and its rights, the project and the version. Scans nothing |
| `status <scan>` | Shows the decision and the findings of a scan |
| `report <scan> <format>` | Downloads the report of a finished scan |
| `init [folder]` | Writes the project file |

`<scan>` is the ID that `scan` prints. `status` and `report` need an API key that ran this scan. Without a folder, the current one counts. `keystone-scanner <command> --help` shows the options of a command.

### Options for the connection

`scan`, `doctor`, `status` and `report` take these.

| Option | What it sets |
| --- | --- |
| `--control-plane-url <address>` | The Control Plane, for example `https://cp.example.com:8443`. Name several in quotation marks with commas, or repeat the option. The next one is asked when one does not answer |
| `--api-key-file <file>` | The file with the API key |
| `--ca-file <file>` | The certificate authority of the Control Plane. Only this authority is then trusted. Without it, the public authorities and those of this computer are |

An API key is never the value of an option, because other users of a computer can see the options of a running program.

### Options for the project

`scan` and `doctor` take these.

| Option | What it sets |
| --- | --- |
| `--project-key <key>` | The project key of the registered repository. Without it, the address of the Git remote finds the project |
| `--project-file <file>` | Another project file |

### Options of one command

| Option | Command | What it does |
| --- | --- | --- |
| `--report <format>=<file>` | `scan` | Writes a report when the decision is there, for example `sarif=keystone.sarif`. Can be given several times |
| `--evidence-file <file>` | `scan` | Writes what the scanner found, before the policy judged it. Secret values are not in it |
| `--new-scan` | `scan` | Scans again, although this source has a result |
| `--allow-uncommitted` | `scan` | Also scans changes that are not committed |
| `--no-wait` | `scan` | Ends when the result was sent. The exit code is then 7, which a build server shows as a failure. Not together with `--report` or `--wait-seconds` |
| `--wait` | `status` | Waits for the decision |
| `--wait-seconds <number>` | `scan`, `status` | How many seconds to wait, from 1 to 3600. Without it, 900. With `status`, only together with `--wait` |
| `--output <file>` | `report` | Writes the report into a file. Without it, the report goes to the terminal |
| `--project-key <key>` | `init` | Writes this key into the project file |
| `--force` | `init` | Replaces a project file that is there |
| `--json` | `scan`, `doctor`, `status` | Prints one JSON document for programs |

| Format | What you get |
| --- | --- |
| `sarif` | SARIF, for code scanning in your Git host |
| `cyclonedx` | A bill of materials in CycloneDX 1.7 |
| `cyclonedx-1.6` | The same in CycloneDX 1.6 |
| `json` | The result as Keystone keeps it |

Reports need the permission `keystone:ci:artifacts`. A key made with the preset **Keystone pipeline key** has it. When a permission is missing, the scan ends with exit code 3 before it reads the source, and names the permission.

An older result with the name of a report or an evidence file is removed before the scan, also when the scan then fails. So a pipeline never takes an old result for a new one. When another file has this name, the scanner leaves it as it is and ends with exit code 2.

## What it answers

```text
critical  src/session.py:12  MD5 is broken
          Use SHA-256.

Not passed. The source breaks the policy of its project. 1 finding.
Details: https://cp.example.com:8443/keystone/scans/4b0d9f3e-6f0c-4f0e-9d0a-2f6f3f0f8a11
Scan ID: 0c7e6c2a-9a5b-4a83-8f0c-1a4d0b7c9e55
```

The worst findings come first. The terminal shows the first 50, and the Console and `--json` show all of them.

The answer goes to the standard output, and messages go to the standard error. The scanner writes no log file.

## Variables

| Variable | What it sets |
| --- | --- |
| `KEYSTONE_CONTROL_PLANE_URL` | The Control Plane, or several with commas |
| `KEYSTONE_API_KEY_FILE` | The file with the API key |
| `KEYSTONE_API_KEY` | The API key itself, where a pipeline has no file |
| `KEYSTONE_CA_FILE` | The certificate authority of the Control Plane |
| `HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY` | The proxy |

An option counts more than a variable, and a variable more than the [settings of the computer](install-the-scanner.md#set-the-address-for-the-whole-computer). A file with the API key counts more than the key in `KEYSTONE_API_KEY`. Prefer the file: every program that a pipeline starts can read its variables.

GitHub Actions, GitLab CI, Azure Pipelines, Bitbucket Pipelines and Jenkins are recognized by their own variables. When a run has the variables of two of them, name the right one. For another build server, choose `generic` and set the others yourself.

| Variable | What it sets |
| --- | --- |
| `KEYSTONE_CI_PROVIDER` | `github_actions`, `gitlab_ci`, `azure_pipelines`, `bitbucket_pipelines`, `jenkins` or `generic` |
| `KEYSTONE_CI_REPOSITORY`, `KEYSTONE_CI_WORKFLOW`, `KEYSTONE_CI_JOB`, `KEYSTONE_CI_RUN_ID` | What ran |
| `KEYSTONE_CI_BRANCH` | The branch, when the build server checks out a commit without its branch |
| `KEYSTONE_PR_NUMBER`, `KEYSTONE_PR_HEAD_REF`, `KEYSTONE_PR_BASE_REF`, `KEYSTONE_PR_BASE_SHA` | The pull request |

[Repositories](../repositories/README.md) shows the newest scan of the main branch. A scan of another branch, of a pull request, of a folder inside the checkout or with changes that are not committed is only in [Scans](../scans/README.md). The main branch is a setting of the [registered repository](../repositories/register-a-repository.md#name-the-repository).

## The project file

`keystone-scanner init --project-key payments-api` writes `keystone-project.toml` into the current folder. Commit it with your code. It holds no secret.

```toml
schema_version = 3
project_key = "payments-api"
folder = "."
allow_uncommitted = false
wait_seconds = 900
```

| Setting | What it means | Without it |
| --- | --- | --- |
| `schema_version` | The form of this file. Always 3 | Required |
| `project_key` | The project key. 2 to 120 small letters, digits, `.`, `_` and `-`, with a letter or digit at both ends | The Git remote decides |
| `repository_id` | The ID of the repository in place of its project key | The Git remote decides |
| `folder` | The folder to scan, seen from this file. It cannot lie outside of the folder of this file | The folder that was named, or the current one |
| `allow_uncommitted` | Also scans changes that are not committed | `false` |
| `wait_seconds` | How many seconds the scanner waits for the decision, from 1 to 3600 | 900 |

The scanner reads the file in the folder that it scans. When there is none, it reads the one in the current folder, if the scanned folder lies in it. An option counts more than this file.

The file cannot name the Control Plane, because everybody who can commit can change it. Otherwise a commit could send your API key to another server.

Which paths are scanned, the limits and the gate are settings of the registered repository. A file in the repository cannot weaken them. See [Register a repository](../repositories/register-a-repository.md).

## One scan for the same source

Runs on the same source under the same policy share one scan, also when they use different API keys of the repository.

| What you do | What happens |
| --- | --- |
| Run it again on an unchanged commit | You get the finished result, with a sentence that says when it was scanned |
| Start two pipelines at the same moment | One sends the result, and both get the decision |
| Run it again after a scan failed, was cancelled or could not read everything | It scans again |
| Change the code or the policy | It scans again |
| Use `--new-scan` | It scans again |
| Set the default branch back to an older commit | You get the result of that commit. Scan it once with `--new-scan`, so that the Console shows it as the state of the branch |

When an upload is interrupted, the next run goes on where it stopped. For this, the scanner keeps the evidence in the cache folder of the user, without the API key, for one day. On another computer, the next run waits until the upload said nothing for five minutes, and then scans again.

## Examples for pipelines

Before the first run:

1. Make an API key with the preset **Keystone pipeline key**, register the repository, and choose the key under its **Pipeline keys**. See [Register a repository](../repositories/register-a-repository.md). The key stops when the person who made it loses the Keystone permissions or leaves. Then someone who has them rotates it.
2. Run `keystone-scanner init --project-key payments-api` in your code, and commit the file.
3. Keep the API key in the secret store of the build server.

Put your address in the place of `cp.example.com`. When the build server does not trust the certificate of the Control Plane, also set `KEYSTONE_CA_FILE` to the file of its certificate authority.

### An image with the scanner

GitLab CI and Jenkins start this image. Build it beside the downloaded package, and put it into your own registry.

```dockerfile
FROM debian:12-slim
COPY polarstrike-keystone-scanner-1.0.0-linux-amd64.deb /tmp/scanner.deb
RUN apt-get update \
 && apt-get install --yes --no-install-recommends ca-certificates git /tmp/scanner.deb \
 && rm -rf /tmp/scanner.deb /var/lib/apt/lists/*
```

### GitHub Actions

Save this as `.github/workflows/keystone.yml`. The secret `KEYSTONE_API_KEY` holds the API key. `SCANNER_PACKAGE` is the address where you keep the downloaded DEB package, and `SCANNER_SHA256` is its SHA-256 from the Console.

```yaml
name: Keystone

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  security-events: write

jobs:
  keystone:
    runs-on: ubuntu-24.04
    env:
      KEYSTONE_CONTROL_PLANE_URL: https://cp.example.com:8443
      SCANNER_PACKAGE: https://files.example.com/polarstrike-keystone-scanner-1.0.0-linux-amd64.deb
      SCANNER_SHA256: put-the-sha-256-of-the-package-here
    steps:
      - uses: actions/checkout@v5

      - name: Install the scanner
        run: |
          package="$RUNNER_TEMP/scanner.deb"
          curl --fail --silent --show-error --location --output "$package" "$SCANNER_PACKAGE"
          echo "$SCANNER_SHA256  $package" | sha256sum --check
          sudo apt-get install --yes "$package"

      - name: Scan
        env:
          KEYSTONE_API_KEY: ${{ secrets.KEYSTONE_API_KEY }}
        run: keystone-scanner scan --report sarif=keystone.sarif

      - name: Show the findings in GitHub
        if: ${{ !cancelled() && hashFiles('keystone.sarif') != '' }}
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: keystone.sarif
          category: keystone
```

The Control Plane must be reachable from the runner, so use a runner of your own when it is in a private network. GitHub gives no secrets to a pull request from a fork, so the scan of such a pull request ends with 2. The last step needs code scanning in the repository. Leave it out when you do not have it.

### GitLab CI

Save this as `.gitlab-ci.yml`. In **Settings**, **CI/CD**, **Variables**, add `KEYSTONE_API_KEY_FILE` with the type **File**, the visibility **Masked**, and the API key as its value.

```yaml
stages: [test]

keystone:
  stage: test
  image: registry.example.com/build/keystone-scanner:1.0.0
  variables:
    KEYSTONE_CONTROL_PLANE_URL: https://cp.example.com:8443
  script:
    # GitLab writes the file so that everybody can read it.
    - chmod 600 "$KEYSTONE_API_KEY_FILE"
    - keystone-scanner scan --report sarif=keystone.sarif
  artifacts:
    when: always
    paths: [keystone.sarif]
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

### Jenkins

Save this as `Jenkinsfile`. Add the API key in Jenkins as a credential of the kind **Secret file** with the ID `keystone-api-key`. The Docker Pipeline plugin starts the image.

```groovy
pipeline {
  agent { docker { image 'registry.example.com/build/keystone-scanner:1.0.0' } } // external: the word of Jenkins
  environment {
    KEYSTONE_CONTROL_PLANE_URL = 'https://cp.example.com:8443'
  }
  stages {
    stage('Keystone') {
      steps {
        withCredentials([file(credentialsId: 'keystone-api-key', variable: 'KEYSTONE_API_KEY_FILE')]) {
          sh 'keystone-scanner scan --report sarif=keystone.sarif'
        }
      }
    }
  }
  post {
    always {
      archiveArtifacts artifacts: 'keystone.sarif', allowEmptyArchive: true
    }
  }
}
```

## Exit codes

| Number | What happened | What to do |
| --- | --- | --- |
| 0 | The source passed the gate of the repository | Nothing |
| 1 | The source did not pass the gate | Repair the findings that the scanner shows |
| 2 | A wrong option or setting | Follow the sentence |
| 3 | Keystone refused the request, the checkout has changes that are not committed, or the scan failed or could not read everything | Follow the sentence, or open the run and read **What it could not read** |
| 4 | The Control Plane was not reached | Check the address and the network, then run the same command again |
| 7 | Sent, but there is no decision yet | Ask later with `keystone-scanner status <scan> --wait` |
| 130 | Stopped, by a person or the build server, or cancelled in the Console | Scan again when you need the result |

Only 0 is a pass. A build server that treats every other number as a failure does the right thing.

## Next steps

- [Install the Keystone Scanner](install-the-scanner.md)
- [Register a repository](../repositories/register-a-repository.md)
- [Scans](../scans/README.md)
