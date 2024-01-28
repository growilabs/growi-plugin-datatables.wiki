## Protected Branch Role

| Branch Name | Role | Note |
| ----------- | ---- | ---- |
| `main` | Development of `release/current` |  |
| `release/current` | Latest release in main stream versions | Mainstream is often set to the same major version as the latest release version. For example, if version 6 is the main stream and version 7 is being developed in parallel, `release/current` is the latest of version 6. |
| `dev/$Z.$Y.x` | Development of `release/$Z.$Y.x` | Must be full version to patch version |
| `release/$Z.$Y.x` | Latest release of version in `$Z.$Y` | Must be full version to patch version. For example, "release/7.0.x" is latest release in v7.0. If already released "7.0.2" then it represent "7.0.2". |

## Rules of Topic Branch Name / Rules of Pull Request Title

| Story Category | Topic Branch Name | Pull Request Title | Label of Pull Request (MANDATORY) |
| -------------- | ------------------------------ | -------------------------------------- | ------------------------------- |
| Support Story | `/^support\/.+/` | `/^support/i` etc... | `type/support` |
| Improvement Story | `/^imprv\/.+/` | `/^imprv/i` | `type/improvement` |
| Fix Story | `/^fix\/.+/` | `/^fix/i` | `type/bug` |
| Feature Story | `/^feat\/.+/` | `/^feat/i` | `type/feature` |

- For Maintener / For Contributor
  - Story Category
    - [/Tips/Agile#agile-ツール利用に関する-weseek-内基本ルール](https://tips.weseek.co.jp/5fb747a7a1ba4200489a4a89#agile-ツール利用に関する-weseek-内基本ルール)
  - Rules of Topic Branch Name and Pull Request Title
    - see. https://github.com/weseek/growi-plugin-datatables/blob/main/.github/release-drafter.yml
  - Rules of Label of Pull Request (MANDATORY)
    - see. https://github.com/weseek/growi-plugin-datatables/labels


## Release Notes / Change Logs

Release notes and change logs are generated automatically.

- Release notes can be found at https://github.com/weseek/growi-plugin-datatables/releases.
- Change logs can be found at https://github.com/weseek/growi-plugin-datatables/blob/main/CHANGELOG.md.

These are categorized by pull request labels.
Many labels are automatically assigned by GitHub Action.
However, some labels, such as breaking changes, must be manually labeled by the maintainer.

- For Maintener / For Contributor
  - Labels that need to be added manually
    - `type/breaking`
      - Add the label when a pull request contains breaking changes
    - `flag/exclude-from-changelog`
      - Add the label if you want to exclude a pull request from change logs


## Git Flow

``` mermaid
---
title: Git flow to update the latest version
---
gitGraph
  branch release/current order: 1
  commit
  commit id: "'GitHub action' automatically release version to 6.0.1" tag: "6.0.1"
  checkout main
  commit id: "Begin of 6.0.2-RC.0"
  branch TOPIC-BRANCH1
  checkout TOPIC-BRANCH1
  commit id: "some1..."
  commit id: "youe1..."
  commit id: "...change1"
  checkout main
  merge TOPIC-BRANCH1
  branch TOPIC-BRANCH2
  checkout TOPIC-BRANCH2
  commit id: "some2..."
  commit id: "youe2..."
  commit id: "...change2"
  checkout main
  merge TOPIC-BRANCH2
  checkout release/current
  merge main id: "Maintainer releases manually"
  commit id: "'GitHub action' automatically release version to 6.0.2. Update CHANGELOG.md" tag: "6.0.2"
  branch support/prepare-v6.0.3-RC.0 order: 2
  checkout support/prepare-v6.0.3-RC.0
  commit id: "Bump version to 6.0.3-RC.0"
  checkout main
  merge support/prepare-v6.0.3-RC.0 id: "'mergify' automatically merges. Begin of 6.0.3-RC.0"
```

``` mermaid
---
title: Git flow to update the specific version
---
gitGraph
  branch release/7.0.x order: 1
  commit
  commit id: "'GitHub action' automatically bump version to 7.0.1" tag: "7.0.1"
  branch dev/7.0.x
  checkout dev/7.0.x
  commit id: "Begin of 7.0.2-RC.0"
  branch TOPIC-BRANCH1
  checkout TOPIC-BRANCH1
  commit id: "some1..."
  commit id: "youe1..."
  commit id: "...change1"
  checkout dev/7.0.x
  merge TOPIC-BRANCH1
  branch TOPIC-BRANCH2
  checkout TOPIC-BRANCH2
  commit id: "some2..."
  commit id: "youe2..."
  commit id: "...change2"
  checkout dev/7.0.x
  merge TOPIC-BRANCH2
  checkout release/7.0.x
  merge dev/7.0.x id: "Maintainer releases manually"
  commit id: "'GitHub action' automatically release version to 7.0.2. Update CHANGELOG.md" tag: "7.0.2"
  branch support/prepare-v7.0.3-RC.0 order: 2
  checkout support/prepare-v7.0.3-RC.0
  commit id: "Bump version to 7.0.3-RC.0"
  checkout dev/7.0.x
  merge support/prepare-v7.0.3-RC.0 id: "'mergify' automatically merges. Begin of 7.0.3-RC.0"
```

### 次のマイナーバージョンまたはメジャーバージョンリリース準備をする方法

1. `dev/$Z.$Y.x`, `release/$Z.$Y.x` ブランチを作る
    - `release/$Z.$Y.x` は release/current から派生させる
    - `dev/$Z.$Y.x` は main から派生させる
2. ベースとするリリースを pre-release として作成する
    - "Draft a new release" ボタンを押す
    - 以下の情報で Release を作成する (release drafter が commitish (`dev/$Z.$Y.x`) から last release を探すために必要)
        - Tag: `v$Z.$Y.x-base` (新規作成する)
        - Target: `dev/$Z.$Y.x`
        - Release Title: `v$Z.$Y.x-base`
        - Describe this release: ex. "base of v$Z.$Y.x"
3. `dev/$Z.$Y.x` の package.json のバージョンを上げる (次バージョンの RC.0 にする)
    - ex. `dev/7.1.x` を作成し、package.json のバージョンが 7.0.1-RC.0 だった場合は 7.1.0-RC.0 にする
