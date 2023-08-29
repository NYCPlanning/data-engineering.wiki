## Planning and tracking work

To plan and track work, we generally use:
- [Data Engineering](https://github.com/orgs/NYCPlanning/projects/27) github project
- Issues in repos
- Microsoft Teams channel named Data Engineering

Our [Data Engineering](https://github.com/orgs/NYCPlanning/projects/27) github project focuses on Issues rather than Issues and PRs. We primarily use it to indicate the priority, status, and planned sprint of an Issue. There are different views (boards, tables, roadmaps) of the same set of Issues to focus on specific aspects of them.

We use this repo's [Milestones](https://github.com/NYCPlanning/data-engineering/milestones) to document our quarterly priorities in relation to our [Mission](https://github.com/NYCPlanning/data-engineering/wiki#our-mission).

## Repos

Previously, every data product the team built had it's own repo. We now use:
- [`data-engineering`](https://github.com/NYCPlanning/data-engineering) to build all data products and the [QAQC app](https://de-qaqc.nycplanningdigital.com/)
- [`db-data-library`](https://github.com/NYCPlanning/db-data-library) to extract source data to S3 file storage
- [`edm-overview`](https://github.com/NYCPlanning/edm-overview/) to track cross-team work within Enterprise Data Management

> :construction: Although we've consolidated our primary data products and archived their repos, there are some that are still maintained and built in their own repos.

## Building data products

We primarily use github actions to build a dataset. Those builds often expect all source data to have already been extracted to our S3 bucket named `recipes`. We use [`db-data-library`](https://github.com/NYCPlanning/db-data-library) to do those extractions.

For some data products, we use the [Data Engineering QAQC website](https://edm-data-engineering.nycplanningdigital.com/?page=Home) to review build outputs.

### Steps

1. Ensure source data is ...
2. ...
3. Share build output

> :construction: Although we've consolidated our primary data products and begun standardizing their build processes, there are some that are still very unique and/or built in their own repos.

## Github use

### Branches

We have a single `main` branch and many feature branches. Feature branches are merged to `main` via reviewed Pull Requests.

In order to have more atomic and meaningful commits on `main`, we strongly encourage rebasing or squashing commits when merging to `main`.

### Pull Requests

- Open a draft PR early in the development process. Stubs are okay for the PR description but a descriptive title and at least a stub or link to an issue with relevant information is helpful for reviewers.
- Request input on specific bits of code whenever you'd like during development process. It's easiest to do this on lines of code in the PR diffs. For higher-level brainstorms, starting a conversation in an issue or in Teams might be easier in order to organize the conversation and not overly clutter the PR.
- Mark the PR as Ready for Review and request the reviewer(s) when development on the branch is finished.
- Implement changes as needed, re-request final review (from same reviewer) after significant changes, and merge to main when the PR is approved! 🎉

### Rebasing

> :construction: Will update this after team chats about rebase workflows.

### Resetting

1. Reset the local copy of the feature branch via `git reset --soft main`
2. Commit changes
3. Force push the new feature branch commits via `git push --force-with-lease`

### Squashing

When merging a feature branch, use the `Squash and merge` option in the PR.

## Local setup

Generally, these are the programs we use for local development:

- VS Code
- Docker Desktop
- Cyberduck
- DBeaver

With VS Code, we use [dev containers](https://code.visualstudio.com/docs/devcontainers/containers) to create isolated local environments. These containers are defined in a repo using files in a top-level directory named `.devcontainer`.

Outside of a dev container, we may use python virtual environments. There are many ways to do this and one of our favorites is [pyenv](https://github.com/pyenv/pyenv).

In order to manage python packages for each data product codebase or repo, we often use [pip-tools](https://github.com/jazzband/pip-tools) to allow us to:

1. write a list of packages in a file like `requirements.in` or `pyproject.toml`
2. compile a list of their pinned versions and dependencies to generate a `requirements.txt`
3. install the compiled list of packages

## Style guides

We use [`black`](https://black.readthedocs.io/en/stable/) and [`sqlfluff`](https://docs.sqlfluff.com/en/stable/index.html) to lint and format our python and SQL code.

```bash
black --diff --color --check directory/file.py
black directory/file.py

sqlfluff lint products/.../file.sql
sqlfluff fix products/.../file.sql
```

### Code

- [Google python](https://google.github.io/styleguide/pyguide.html)
- [Gitlabs SQL](https://about.gitlab.com/handbook/business-technology/data-team/platform/sql-style-guide/)
- [Gitlab dbt](https://about.gitlab.com/handbook/business-technology/data-team/platform/dbt-guide/#vscode-extension-dbt-power-user)

### Data

- [dbt best practices](https://docs.getdbt.com/guides/best-practices)
- [dbt glossary](https://docs.getdbt.com/glossary)
- [Gitlab data infrastructure](https://about.gitlab.com/handbook/business-technology/data-team/platform/infrastructure/)
- [Column names as contracts](https://emilyriederer.netlify.app/post/column-name-contracts/)

## Other noteworthy things

- python
  - sql database connections ([Gitlab orchestration_utils example](https://gitlab.com/gitlab-data/gitlab-data-utils/-/blob/master/gitlabdata/orchestration_utils.py))
- sql
  - [Boosting PostGIS Performance](https://symphony.is/blog/boosting-postgis-performance)
- bash
  - raising errors with [`set -e`](http://mywiki.wooledge.org/BashFAQ/105)
- github [Emoji-Cheat-Sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)