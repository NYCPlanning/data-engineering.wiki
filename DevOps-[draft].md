## Repos

- [data-engineering](https://github.com/NYCPlanning/data-engineering)
- [data-engineering-qaqc](https://github.com/NYCPlanning/data-engineering-qaqc)

Data Engineering now uses the `data-engineering` repo to build all data products and `data-engineering-qaqc` to generate a website for data QAQC. Previously, every data product had it's own repo.
> :construction: This `data-engineering` repo is a work in progress. Although we've consolidated our primary data products and archived their repos, there are many others that are still maintained and built in their own repos.

## Local setup

...

- to describe repos, workflows, best practices/principles, local environment setups
  - pyenv, [pip-tools](https://github.com/jazzband/pip-tools)

## Style guides

...

- to link to favorite style guides
  - code style: [[Google python style guide](https://google.github.io/styleguide/pyguide.html)](<https://google.github.io/styleguide/pyguide.html>), [[Gitlabs SQL style guide](https://about.gitlab.com/handbook/business-technology/data-team/platform/sql-style-guide/)](<https://about.gitlab.com/handbook/business-technology/data-team/platform/sql-style-guide/>), [[Gitlab dbt style guide](https://about.gitlab.com/handbook/business-technology/data-team/platform/dbt-guide/#vscode-extension-dbt-power-user)](<https://about.gitlab.com/handbook/business-technology/data-team/platform/dbt-guide/#vscode-extension-dbt-power-user>)
  - data: [[Column names as contracts](https://emilyriederer.netlify.app/post/column-name-contracts/)](<https://emilyriederer.netlify.app/post/column-name-contracts/>), [[Gitlab data infrastructure](https://about.gitlab.com/handbook/business-technology/data-team/platform/infrastructure/)](<https://about.gitlab.com/handbook/business-technology/data-team/platform/infrastructure/>)
  - python database connections: [[Gitlab orchestration_utils](https://gitlab.com/gitlab-data/gitlab-data-utils/-/blob/master/gitlabdata/orchestration_utils.py)](<https://gitlab.com/gitlab-data/gitlab-data-utils/-/blob/master/gitlabdata/orchestration_utils.py>)

## Other considerations

...

- to describe important considerations/gotchas for the languages we use
  - bash: `[set -e](http://mywiki.wooledge.org/BashFAQ/105)`, …
  - python: pyenv, …
  - sql: postgres, [[Boosting PostGIS Performance](https://symphony.is/blog/boosting-postgis-performance)](<https://symphony.is/blog/boosting-postgis-performance>), …
