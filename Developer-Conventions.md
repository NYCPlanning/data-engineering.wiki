## Github use

### Repos

Previously, every data product the team built had it's own repo. We now use:

- [`data-engineering`](https://github.com/NYCPlanning/data-engineering) to build all data products, build, the [QA app](https://de-qaqc.nycplanningdigital.com/), and extract source data to S3 file storage
- [`edm-data-operations`](https://github.com/NYCPlanning/edm-data-operations) to alert ITD's QA team of certain data updates
- [`db-gru-qaqc`](https://github.com/NYCPlanning/db-gru-qaqc) to run QAQC checks for GRU-maintained products
- [`python-geosupport`](https://github.com/NYCPlanning/python-geosupport) to create python bindings for DCP's geocoding software called Geosupport

### Branches

We have a single `main` branch and many feature branches. Feature branches are merged to `main` via pull requests.

### Commits

In the interest of more atomic and meaningful commits on `main`, we strongly encourage:

- cleaning up commits before seeking review
- rebasing or squashing commits when merging a PR

To clean up commits on a dev branch:

1. Casually make commits to your dev branch
2. Locally rewrite your dev branch's history using `git rebase -i main` or `git reset --soft main`
3. Force push the new commits via `git push --force-with-lease`

> [!NOTE]
> See [these tips](https://stackoverflow.com/a/6217314/3984170) to split up a commit on a dev branch.

### Pull requests

Open a draft PR early in the development process. A descriptive title, links to relevant issues, or a short description are good ways to help reviewers get relevant information. Draft PRs are also helpful for the author to keep track of what's been done

PRs must have descriptions of the changes present.

For especially significant code, try to explain it for reviewers or request input during development:
- It's easiest to do this on lines of code or an entire file in the PR diffs.
- For higher-level brainstorms, starting a conversation in an issue or in Teams might be easier in order to organize the conversation and not overly clutter the PR.

Mark the PR as Ready for Review and request the reviewer(s) when development on the branch is finished.

Implement changes as needed, re-request final review after significant changes, and merge to main when the PR is approved! 🎉

## Code formatting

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
## dbt

See dbt's own [style guide](https://docs.getdbt.com/best-practices/how-we-style/0-how-we-style-our-dbt-projects) for reference.

We use [`dbt-checkpoint`](https://github.com/dbt-checkpoint/dbt-checkpoint) to validate our dbt project conventions.

```bash
# Environment variables required by the product's profiles.yml file must be set
dbt deps --profiles-dir products/product_directory --project-dir products/product_directory
dbt seed --profiles-dir products/product_directory --project-dir products/product_directory
pre-commit run --all-files
```

### Model Folders/File Structure

We largely follow dbt's conventions but don't love the term "marts" for product/output tables, so we have
- staging
- intermediate
- product

#### `product`

**product** models are output tables. They often have columns renamed for the purpose of business users. Every table that is exported and packaged as part of a build should be defined here.

Product tables do **not** need a prefix.

#### `staging`

**staging** models largely follows [dbt](https://docs.getdbt.com/best-practices/how-we-structure/2-staging)'s idea - any preprocessing step that **does not join other tables** and does relatively simple operations on data **without fundamentally changing the structure of the data** can be a staging table.

All staging tables should have `stg__` prefix.

We're still deciding a bit if every data source needs a staging table, for now we're tentatively saying intermediate tables can directly reference source tables. But if you find yourself renaming columns, padding strings, etc. on a source table in an intermediate script, you should probably create a staging table. There is a bit of an exception in which what could be a staging table would be better suited in an intermediate table. But before getting into that...

#### `intermediate`

**intermediate** models are everything else, i.e. the actual "transformation" logic of the pipeline.

All intermediate tables should have `int__` prefixes. It's perfectly fine to have a bunch of intermediate files all at the root level of this folder, if they're logically named. However, we encourage grouping by subfolders within the intermediate folder logically by the entities represented.

In the case of `green_fast_track`, many different data sources had transformations applied and then were buffered to create many tables of buffered geometries, to be used in the logic of flagging pluto lots. These can all go in `intermediate/buffers` (with prefixes to filenames `int_buffers__`). This is where an exception to the staging logic above might apply. Some buffers were inherently complex and required joining tables to calculate. Therefore, they do not belong in staging, so the `buffers` folder is in intermediate and not staging. However, there are also buffers that were created by performing relatively basic operations on a single data source. This could very much live in staging. But since other buffers are already being grouped in an intermediate subfolder, any would-be staging buffers can be put there instead.

### Style guides

#### Code

- [Google python](https://google.github.io/styleguide/pyguide.html)
- [dbt Labs sql](https://docs.getdbt.com/best-practices/how-we-style/2-how-we-style-our-sql)
- [Gitlab sql](https://about.gitlab.com/handbook/business-technology/data-team/platform/sql-style-guide/)
- [Gitlab dbt](https://about.gitlab.com/handbook/business-technology/data-team/platform/dbt-guide/#vscode-extension-dbt-power-user)

#### Data

- [dbt best practices](https://docs.getdbt.com/guides/best-practices)
- [dbt glossary](https://docs.getdbt.com/glossary)
- [pre-commit dbt](https://docs.getdbt.com/blog/enforcing-rules-pre-commit-dbt)
- [Gitlab data infrastructure](https://about.gitlab.com/handbook/business-technology/data-team/platform/infrastructure/)
- [Column names as contracts](https://emilyriederer.netlify.app/post/column-name-contracts/)

## Learning resources

- [dbt video series](https://www.youtube.com/playlist?list=PLy4OcwImJzBLJzLYxpxaPUmCWp8j1esvT)
- [dbt jinja cheat sheet](https://datacoves.com/post/dbt-jinja-functions-cheat-sheet)

### Links
- python
  - sql database connections ([Gitlab orchestration_utils example](https://gitlab.com/gitlab-data/gitlab-data-utils/-/blob/master/gitlabdata/orchestration_utils.py))
- sql
  - [Boosting PostGIS Performance](https://symphony.is/blog/boosting-postgis-performance)
- bash
  - raising errors with [`set -e`](http://mywiki.wooledge.org/BashFAQ/105)
- github [Emoji-Cheat-Sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)
