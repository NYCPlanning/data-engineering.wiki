## Planning

To plan and track work we use

- [milestones](https://github.com/NYCPlanning/data-engineering/milestones?direction=asc&sort=due_date&state=open)
- [issues](https://github.com/NYCPlanning/data-engineering/issues)
- the [Data Engineering github project](https://github.com/orgs/NYCPlanning/projects/27)
- the Data Engineering channel in Microsoft Teams

Our github project focuses on milestones and issues rather than PRs. We use it to track projects, priorities, and timelines.

We use milestones to create and track projects by grouping issues. We also use quarterly milestones to document priorities and group data updates.

> [!NOTE]
> Milestones only have a few features: title, description, and due date. If documenting discussions, notes, or updates is important for a project, it may be helpful to create a top-level [project issue](https://github.com/NYCPlanning/data-engineering/labels/project).
>
> We add `[closed]` and `[future]` to milestone titles so we can filter them out in our github project views.

We use the [DE Data Catalog](https://nyco365.sharepoint.com/:x:/r/sites/NYCPLANNING/Shared%20Documents/Data%20Engineering/Data%20Engineering%20Data%20Catalog.xlsx?d=w044c6dbbc2e546fe962e062264e627be&csf=1&web=1&e=qFlS7g&nav=MTJfQTFfezJFQjM3QzhCLUExRkItNEM4Ny1CNEEzLTNFMjE0REY4RUY1M30) excel file in SharePoint to document the release schedule for our data products.

We use the [DE Projects by Year](https://nyco365.sharepoint.com/:x:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/PROJECT%20PLANNING/DE%20Projects%20by%20year.xlsx?d=wf9ab3db6a20548f4bec2e9283b86fb01&csf=1&web=1&e=Q0khf8&nav=MTVfezA3NUJDNTBDLTdDN0YtNDA0NC04Q0NBLTU2RjFENkE2NTZFN30) excel file in SharePoint to plan projects for the upcoming year.

## Team

Our periodic meetings are

- daily standup
- biweekly sprint retro & planning
  - during the first standup
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Sprint%20plannings.docx?d=wbb6b79c4814f49be878d058f6f954138&csf=1&web=1&e=psR8TW)
- biweekly roadmapping
  - before sprint retro
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Roadmap%20meetings.docx?d=wadc92334813f474fb7a6ef9817008612&csf=1&web=1&e=vwIIsr)
- quarterly retro & planning
  - before the last sprint of a quarter
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Quarterly%20plannings.docx?d=w6f207d5bf45a435a8d7d1fa19d9cfa57&csf=1&web=1&e=0Frzzm)

To coordinate cross-team work we use the [GDE Q4 Spint Outline](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/GDE%20-%20Q4%20sprint%20outline.docx?d=w14a3315bd0504ae595f74599b0d3d0d8&csf=1&web=1&e=hZoDC3) and the [`edm-overview`](https://github.com/NYCPlanning/edm-overview/) repo.

## Data Platform

<a href=https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/data_platform.drawio.png><img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/data_platform.drawio.png" width='1000'>

## Building data products

We use github actions to build data products.

Builds expect all source data to be extracted to our S3 bucket named `edm-recipes`. We use [`db-data-library`](https://github.com/NYCPlanning/db-data-library) to do those extractions.

Runs of our primary build action are [here](https://github.com/NYCPlanning/data-engineering/actions/workflows/build.yml).

For some data products, we use our [Data Engineering QA website](https://de-qaqc.nycplanningdigital.com) to review build outputs.

### Steps

<a href=https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/workflow_product_build.drawio.png><img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/workflow_product_build.drawio.png" width='1000'>

> :construction: This diagram is from a dev branch, not main yet

1. Ensure source data is ...
2. ...
3. Share build output 

> :construction: Although we've consolidated our primary data products and begun standardizing their build processes, there are some that are still very unique and/or built in their own repos.

## Github use

### Repos

Previously, every data product the team built had it's own repo. We now use:

- [`data-engineering`](https://github.com/NYCPlanning/data-engineering) to build all data products, build, the [QA app](https://de-qaqc.nycplanningdigital.com/), and extract source data to S3 file storage
- [`db-gru-qaqc`](https://github.com/NYCPlanning/db-gru-qaqc) to run QAQC checks for GRU-maintained products
- [`python-geosupport`](https://github.com/NYCPlanning/python-geosupport) to create python bindings for DCP's geocoding software called Geosupport

> :construction: Although we've consolidated our primary data products and archived their repos, there are some that are still maintained and built in their own repos.

### Branches

We have a single `main` branch and many feature branches. Feature branches are merged to `main` via Pull Requests.

### Commits

In the interest of more atomic and meaningful commits on `main`, we strongly encourage:

- cleaning up commits before seeking review
- rebasing or squashing commits when merging a PR

To clean up commits on a dev branch:

1. Casually make commits to your dev branch
2. Rewrite the dev branch history using either `git rebase -i main` or `git reset --soft main`
3. Force push the new commits via `git push --force-with-lease`

> [!NOTE]
> See [these tips](https://stackoverflow.com/a/6217314/3984170) to split up a commit on a dev branch.

### Pull Requests

Open a draft PR early in the development process. A descriptive title, links to relevant issues, or a short description are good ways to help reviewers get relevant information.

Descriptions of the changes in the PR can be helpful for non-trivial changes.

For specific significant code, try to explain it for reviewers or request input during development:
- It's easiest to do this on lines of code or an entire file in the PR diffs.
- For higher-level brainstorms, starting a conversation in an issue or in Teams might be easier in order to organize the conversation and not overly clutter the PR.

Mark the PR as Ready for Review and request the reviewer(s) when development on the branch is finished.

Implement changes as needed, re-request final review (from same reviewer) after significant changes, and merge to main when the PR is approved! 🎉

## Local setup

Generally, these are the programs we use for local development:

- VS Code
- Docker Desktop
- Cyberduck
- DBeaver

With VS Code, we use [dev containers](https://code.visualstudio.com/docs/devcontainers/containers) to create isolated local environments. These containers are defined in a repo using files in a top-level directory named `.devcontainer`.

Outside of a dev container, we may use python virtual environments. There are many ways to do this and one of our favorites is `pyenv` ([repo](https://github.com/pyenv/pyenv), [tutorial](https://realpython.com/intro-to-pyenv/)).

> [!TIP]
> To install a compiled list of packages in a venv use `python3 -m pip install --requirement requirements.txt`
>
> To update installed packages use `python3 -m pip install --ignore-installed -r requirements.txt`
>
> To install `dcpy` use `python3 -m pip install --editable . -c constraints.txt`

In order to manage python packages for each data product codebase or repo, we often use [pip-tools](https://github.com/jazzband/pip-tools) to allow us to:

1. write a list of packages in a file like `requirements.in` or `pyproject.toml`
2. compile a list of their pinned versions and dependencies to generate a `requirements.txt`
3. install the compiled list of packages

## Database management

For most product builds, we use our persistent Postgres DB cluster named `edm-data`. Each product has it's own DB.

To create a new DB for a product using DBeaver:
1. Right click on `edm-data` in the Navigator panel and select Connection View -> Advanced
2. Right click on `edm-data` and select Create -> Database
3. For Database name, use the existing convention of `db-producct_acronym`
4. Change the Tablespace selection from pg_default to Default
5. Click OK
6. Add the postgres extensions we typically use in a build:

    ```sql
    CREATE EXTENSION postgis;
    CREATE EXTENSION fuzzystrmatch;
    ```

## Style guides

We use [`black`](https://black.readthedocs.io/en/stable/) and [`sqlfluff`](https://docs.sqlfluff.com/en/stable/index.html) to lint and format our python and SQL code.

```bash
black --diff --color --check directory/file.py
black directory/file.py

sqlfluff lint products/.../file.sql
sqlfluff fix products/.../file.sql
```

For code comments, we recommend using consistent tags (inspired by [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)):

```python
# TODO refactor this function to make it faster
# ! Deprecated function, do not use
# * This is an important note
# ? Should this variable be renamed for consistency?
```

### Code

- [Google python](https://google.github.io/styleguide/pyguide.html)
- [dbt Labs sql](https://docs.getdbt.com/best-practices/how-we-style/2-how-we-style-our-sql)
- [Gitlab sql](https://about.gitlab.com/handbook/business-technology/data-team/platform/sql-style-guide/)
- [Gitlab dbt](https://about.gitlab.com/handbook/business-technology/data-team/platform/dbt-guide/#vscode-extension-dbt-power-user)

### Data

- [dbt best practices](https://docs.getdbt.com/guides/best-practices)
- [dbt glossary](https://docs.getdbt.com/glossary)
- [pre-commit dbt](https://docs.getdbt.com/blog/enforcing-rules-pre-commit-dbt)
- [Gitlab data infrastructure](https://about.gitlab.com/handbook/business-technology/data-team/platform/infrastructure/)
- [Column names as contracts](https://emilyriederer.netlify.app/post/column-name-contracts/)

## Handy code

### SQL

```sql
-- Query to see the size of all schemas in a database
SELECT schema_name,
       pg_size_pretty(sum(table_size)::bigint),
       (sum(table_size) / pg_database_size(current_database())) * 100 as percent_of_db
FROM (
  SELECT pg_catalog.pg_namespace.nspname as schema_name,
         pg_relation_size(pg_catalog.pg_class.oid) as table_size
  FROM   pg_catalog.pg_class
     JOIN pg_catalog.pg_namespace ON relnamespace = pg_catalog.pg_namespace.oid
) t
GROUP BY schema_name
ORDER BY schema_name;
```

### Links
- python
  - sql database connections ([Gitlab orchestration_utils example](https://gitlab.com/gitlab-data/gitlab-data-utils/-/blob/master/gitlabdata/orchestration_utils.py))
- sql
  - [Boosting PostGIS Performance](https://symphony.is/blog/boosting-postgis-performance)
- bash
  - raising errors with [`set -e`](http://mywiki.wooledge.org/BashFAQ/105)
- github [Emoji-Cheat-Sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)

***

<details>
<summary>Deprecated documentation site</summary>

- [data-engineering-doc](https://github.com/NYCPlanning/data-engineering-doc)

</details>