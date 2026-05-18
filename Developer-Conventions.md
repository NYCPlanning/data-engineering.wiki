## GitHub

### Branches
Single `main` branch. All work happens on feature branches and merges to `main` via pull request.

### Commits
Clean up commits before requesting review — atomic, meaningful commits on `main` are the goal.

```bash
# Rewrite dev branch history before PR review
git rebase -i main        # or: git reset --soft main
git push --force-with-lease
```

Squash or rebase (not merge commit) when merging a PR.

> [!NOTE]
> See [these tips](https://stackoverflow.com/a/6217314/3984170) to split up a commit on a dev branch.

### Pull requests

- Open a **draft PR early** — helps reviewers track in-progress work and gives the author a checklist.
- PRs **must have a description**: title, links to relevant issues, and a summary of changes.
- For significant or non-obvious code, annotate directly on the diff; for higher-level discussion, use an issue or Teams rather than cluttering the PR.
- Mark **Ready for Review** and assign reviewer(s) when development is complete.
- Re-request review after significant changes post-feedback.

## Code formatting

We use [`black`](https://black.readthedocs.io/en/stable/) for Python and [`sqlfluff`](https://docs.sqlfluff.com/en/stable/index.html) for SQL.

```bash
black --diff --color --check directory/file.py
black directory/file.py

sqlfluff lint products/.../file.sql
sqlfluff fix products/.../file.sql
```

For code comments, use consistent tags (inspired by [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)):

```python
# TODO refactor this function to make it faster
# ! Deprecated function, do not use
# * This is an important note
# ? Should this variable be renamed for consistency?
```

## dbt

See dbt's own [style guide](https://docs.getdbt.com/best-practices/how-we-style/0-how-we-style-our-dbt-projects) for reference. We use [`dbt-checkpoint`](https://github.com/dbt-checkpoint/dbt-checkpoint) to validate conventions via pre-commit:

```bash
# Environment variables required by the product's profiles.yml must be set
dbt deps --profiles-dir products/product_directory --project-dir products/product_directory
dbt seed --profiles-dir products/product_directory --project-dir products/product_directory
pre-commit run --all-files
```

### Model layers

We use three layers (dbt's "marts" renamed to "product"):

| Layer | Prefix | Purpose |
|---|---|---|
| `staging/` | `stg__` | Single-source transforms only — column renames, type casts, CRS changes. No joins. |
| `intermediate/` | `int__` | Core transformation logic — joins, business rules, complex calculations. |
| `product/` | _(none)_ | Output tables ready for export. Columns renamed for business users. |

Group related intermediate models into subfolders (e.g. `intermediate/buffers/`, `intermediate/zoning/`) when there are multiple files with a shared domain. Use the subfolder name in the prefix: `int_buffers__`.

If a single-source transform is simple enough for staging but logically belongs alongside complex intermediate models in the same subdomain, putting it in the intermediate subfolder is acceptable.

### Style guides

- [Google Python](https://google.github.io/styleguide/pyguide.html)
- [dbt Labs SQL](https://docs.getdbt.com/best-practices/how-we-style/2-how-we-style-our-sql)
- [GitLab SQL](https://about.gitlab.com/handbook/business-technology/data-team/platform/sql-style-guide/)
- [dbt best practices](https://docs.getdbt.com/guides/best-practices)
- [Column names as contracts](https://emilyriederer.netlify.app/post/column-name-contracts/)

## Learning resources

- [dbt video series](https://www.youtube.com/playlist?list=PLy4OcwImJzBLJzLYxpxaPUmCWp8j1esvT)
- [dbt Jinja cheat sheet](https://datacoves.com/post/dbt-jinja-functions-cheat-sheet)
- [Boosting PostGIS performance](https://symphony.is/blog/boosting-postgis-performance)
- [Bash: raising errors with `set -e`](http://mywiki.wooledge.org/BashFAQ/105)
- [SQL database connections — GitLab example](https://gitlab.com/gitlab-data/gitlab-data-utils/-/blob/master/gitlabdata/orchestration_utils.py)
