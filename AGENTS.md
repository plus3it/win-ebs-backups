# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

WinEBSbackups is a small set of PowerShell scripts that create, expire, and restore EBS volume snapshots for the Windows EC2 instance they run on. They run on that instance, read its identity from the instance metadata service, and use the AWS Tools for PowerShell. A person installs them on a server and schedules them with Windows Task Scheduler (see `README.md`).

This repository is scripts and documentation only. It has no build, no package, and no tests.

### What not to run

The scripts call the AWS API and change real resources. Do not run them:

- `SnapByCgroup.ps1` creates and tags EBS snapshots.
- `SnapMaint.ps1` deletes EBS snapshots.
- `RestoreEBSgroup.ps1` creates and tags EBS volumes.

A person runs these on an EC2 instance. List any needed run as a step for a person in your final report.

### Checks you can run

- `make lint`, the tardigrade-ci lint targets.

### Files

- `SnapByCgroup.ps1` — snapshots the volumes that carry a `Consistency Group` tag with the given value; takes `-congrp`
- `SnapMaint.ps1` — deletes snapshots tagged `Created By` = `Automated Backup` that are older than `-keepdays` (default 7), optionally limited by `-snapgrp`; saved as UTF-16 with CRLF line endings, unlike the other scripts
- `RestoreEBSgroup.ps1` — creates volumes from the snapshots whose `Snapshot Group` tag matches `-snapgrp`
- `README.md` — setup and scheduling procedure
- `README_SnapMaint.md` — arguments and sample output of `SnapMaint.ps1`

### Testing

There are no tests, and the scripts need a live EC2 instance and AWS credentials. Run `make lint`.

### CI/CD

`.github/workflows/lint.yml` runs on every pull request. It calls the reusable `lint.yml` in `plus3it/actions-workflows`, which runs `make docker/run target="lint"` in the pinned tardigrade-ci container and runs actionlint. There are no other workflows.

### Releases

This repository is not versioned or released: it has no `.bumpversion.cfg`, `CHANGELOG.md`, release workflow, or git tags. Skip the version-bump steps in "Before you finish".
