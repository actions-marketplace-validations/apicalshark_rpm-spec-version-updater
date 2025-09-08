
# RPM Spec Version Updater Action

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-View-blue?logo=github)](https://github.com/marketplace/actions/rpm-spec-version-updater)

A composite GitHub Action that automatically checks for new version tags in a remote repository and updates your local RPM `.spec` file.

This action automates the tedious task of keeping your RPM `.spec` file version in sync with an upstream repository. It fetches the latest version tag, intelligently compares it with your local version using `dpkg --compare-versions`, and if it's newer, updates the spec file and commits the change back to your repository.

## Features

-   Fetches all tags from a target repository.
-   Correctly filters for and sorts version-like tags (e.g., `2.10` is correctly identified as newer than `2.9`).
-   Handles optional tag prefixes (e.g., `v1.2.3` or `release-1.2.3`).
-   Updates the `Version:` field in your `.spec` file.
-   Commits and pushes the change back to your repository using the `github-actions[bot]`.

## Usage

To use this action, add the following step to your workflow file (e.g., `.github/workflows/update-spec.yml`).

```yaml
- name: Check for updates and update spec file
  uses: apicalshark/rpm-spec-version-updater@v1.2
  with:
    # The repository to check for new version tags.
    target-repo: 'DavidoTek/ProtonUp-Qt'
    
    # The path to your RPM spec file.
    spec-file: 'ProtonUp-Qt.spec'
    
    # Optional: The prefix on the tags to ignore (e.g., 'v' for 'v2.9.1').
    tag-prefix: 'v'
```

### Permissions

This action commits and pushes to your repository. You **must** grant `write` permissions to the `contents` scope in your workflow file for the action to work correctly.

```yaml
permissions:
  contents: write
```

---

## Complete Example Workflow

Here is a full example of a workflow that runs once a week to check for updates and update the spec file if a new version is found.

```yaml
# .github/workflows/update-spec.yml

name: Update Spec Version

on:
  schedule:
    # Runs every Monday at midnight UTC
    - cron: '0 0 * * 1'
  workflow_dispatch: # Allows manual triggering

# Grant the workflow permissions to push commits
permissions:
  contents: write

jobs:
  check_and_update:
    runs-on: ubuntu-latest
    steps:
      # Step 1: Check out your repository's code
      - name: Checkout local repository
        uses: actions/checkout@v4

      # Step 2: Run the updater action
      - name: Check for updates and update spec file
        uses: apicalshark/rpm-spec-version-updater@v1.2
        with:
          target-repo: 'DavidoTek/ProtonUp-Qt'
          spec-file: 'ProtonUp-Qt.spec'
          tag-prefix: 'v'
```

## Inputs

| Input          | Description                                                                                  | Required | Default            |
| -------------- | -------------------------------------------------------------------------------------------- | :------: | ------------------ |
| `target-repo`  | The repository to check for new tags (e.g., `"DavidoTek/ProtonUp-Qt"`).                        |  `true`  | `N/A`              |
| `spec-file`    | The path to the `.spec` file to update.                                                      |  `true`  | `'package.spec'`   |
| `tag-prefix`   | Optional prefix to remove from the git tag (e.g., `"v"` for `v1.2.3`, or `release-` for `release-1.2.3`). | `false`  | `''` (empty string) |
| `github-token` | The GitHub token used to commit and push changes. The default is usually sufficient.         |  `true`  | `${{ github.token }}` |

## Outputs

| Output         | Description                                                                                              |
| -------------- | -------------------------------------------------------------------------------------------------------- |
| `updated-spec` | Returns `'true'` if the spec file was updated and pushed, otherwise returns `'false'`.                     |
| `new-version`  | The new version string that was written to the spec file. If no update occurred, this will be the existing local version. |


## License

Copyright 2025 ApicalShark

This project is licensed under the [Apache License, Version 2.0](LICENSE). You may obtain a copy of the License at:

```
http://www.apache.org/licenses/LICENSE-2.0
```
