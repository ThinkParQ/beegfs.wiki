# 🐝 Git Workflow

This document is intended for both BeeGFS developers and community contributors who want to
understand how changes flow through the BeeGFS codebase.

TL;DR – The default branch (e.g., main) always tracks the stable head of the latest major release,
while a develop branch collects new feature development for the next major or minor release.

## Overview
This document outlines our Git workflow strategy for managing BeeGFS releases following [semantic
versioning](https://semver.org/). It reflects our desire to:

- Minimize overhead and avoid excessive backporting to multiple branches.
- Keep the default branch (e.g., `main`) stable and always shippable for patch releases.
  - The default branch will be referred to as `main` in this document for simplicity/consistency,
    but the name may differ depending on the repository.
- Support a clear, [predictable release
  lifecycle](https://github.com/ThinkParQ/beegfs/blob/master/SUPPORT.md).

## Diagram

![Git Flow Diagram](git-workflow.drawio.svg)

## Branch Summary

| Branch            | Purpose                                                        |
| ----------------- | -------------------------------------------------------------- |
| `main` (default)  | Stable branch always shippable for patch releases.             |
| `develop`         | Active development branch for the next major or minor release. |
| `username/feat/*` | Feature branches off `develop`                                 |
| `username/fix/*`  | Bug fix branches off `main`                                    |

# 🔁 Development & Release Workflow

## 🔧 Patch Releases
- Bug/cosmetic fixes, doc improvements, and test/CI changes land directly on `main`.
  - Except if these changes only affect functionality in the next major/minor release (e.g., fixing
    a bug in a new feature or adding docs/CI for new features).
- Tag and ship as needed (e.g., `v8.0.1`).
- No need to cherry-pick changes from `main` to `develop` unless they affect ongoing feature work.
  If needed changes from `main` can be periodically merged into `develop` via a merge commit.

## 🧪 Major/Minor Releases

### Development Phase
- Features are developed on `*/feat/*` branches and merged into the `develop` branch.
- Bug fixes only affecting `main` are created from and merged into `main` using `*/bug/*` branches.
  - If a bug fix on `main` affects ongoing work in `develop`, we merge `main` into `develop` as
    needed (with team coordination).

### 🧊 Soft Code Freeze
Prior to a planned major/minor release a soft code freeze will be initiated:

- `main` is merged into `develop` via a merge commit to avoid last minute merge conflicts when later
  merging `develop` into `main`.
- No new PRs are allowed unless critical. The focus is on reviewing/testing/merging outstanding PRs
  to the `develop` branch and ensuring it is stable.
- Depending on the size of the release one or more beta releases may be tagged to allow packages to
  be built for internal/external testing.

### 🧱 Hard Code Freeze
After the soft code freeze a hard code freeze is enacted:

- If additional changes were made on `main` they are merged into `develop` using a merge commit.
- No additional PRs are merged unless critical. The focus is on testing and updating documentation.
- Depending on the size of the release one or more release candidates will be tagged to allow
  packages to be built for final internal/external testing.

###  🚀 Release Day
- On all repos `develop` is merged into `main` using a merge commit to clearly denote the release
  point in the history.
- A tag for the release is pushed to all repos (e.g., `v8.1.0`) triggering package builds.
- Once packages are available in all repositories, the corresponding tag is provided to our release
  automation which handles collecting all packages and building them into the OS package repository.
- The OS package repository is sanity checked then published along with updated user docs.

## 📌 Summary

- Bug/cosmetic fixes, doc improvements, and test/CI changes that don't affect the next major/minor
  version are merged directly to the `main` branch ensuring it is always stable and release-ready.
- The `develop` branch collects all new feature work. As needed changes from `main` are merged to
  `develop` using a merge commit, at minimum ahead of a release as part of the code freezes.
- Right before each release all new features are merged from the `develop` branch into the `main`
  branch using a merge commit.

This workflow helps us remain fast-moving, semver-compliant, and avoid unnecessary overhead from
backporting or managing too many branches.
