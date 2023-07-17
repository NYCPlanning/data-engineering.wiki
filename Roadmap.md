## Overview

This is a long-term vision to improve our infrastructure without major disruptions to our data product releases and operations.

The ideas here inform the short-term work and details which can be found in the [Data Engineering project](https://github.com/orgs/NYCPlanning/projects/27) within this repo.

So far, desired features/changes fall into these general buckets:
* warehouse (and build engine - prod/dev environments, etc - maybe overall storage architecture in general)
* rework of data library
* refactoring of data products (bash -> python, reduce inconsistencies across data products, dbt, etc)
* orchestration/compute resources (obviously not the same thing but pretty entangled)
* expanding qaqc tools (source data qcing being at the top of the list for me. Possibly blocked by our desired re-working of data library)

## Milestones
- [x] start the mono repo
- [ ] build all [primary data products](https://github.com/NYCPlanning/data-engineering/wiki/Data-Catalog#primary-data-products) in mono repo
- [ ] implement a standardized Extract and Load process
- [ ] implement a standardized Transform process
- [ ] ...
- [ ] Celebrate!

## Desired state
- We want data engineering infrastructure that:
  - reduces time spent building and maintaining data pipelines
  - reduces time spent performing updates and QA of datasets
  - standardizes the approaches and code used to build datasets

- The data pipeline we imagine may do the following:
  - extract source data and store it
  - load source data to a persistent data warehouse
  - transform data in the data warehouse to build data products

## Current state
- Our current data engineering infrastructure:
  - extracts and transforms source data before storing it as a sql dump file
  - often uses a temporary database to build a dataset
  - relies heavily on long bash scripts which call python and sql files
  - is spread across dozens of repos

- Pros
  - rigorous versioning of archived source data
  - flexibility/stability of isolated build processes
  - python and sql are mature, popular languages
  - already very cloud-based

- Cons
  - maintenance of many repos
  - cognitive costs of inconsistency across pipelines
  - difficult to test pipelines before production runs
  - long bash scripts
  - post-build questions are hard to answer
  - variety of dataset handoff process to GIS, OSE, Capital Planning, etc.
  - lack of data lineage, end-to-end testing

## Whiteboard pictures
- Current state
  - ![IMG20230516171646](https://github.com/NYCPlanning/edm-overview/assets/7444289/8b495b3f-757c-4d7f-9854-5f962943255c)
- Desired state
  - ![IMG20230517170648](https://github.com/NYCPlanning/edm-overview/assets/7444289/5f55d583-8e19-4f25-a599-cae2cd2860d8)
