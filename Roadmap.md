
> [!WARNING]
> This page is stale and will be made more useful soon. We now use the [DE Roadmap meeting doc](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/_layouts/15/Doc.aspx?sourcedoc=%7BADC92334-813F-474F-B7A6-EF9817008612%7D&file=DE%20Roadmap%20meetings%20notes.docx&action=default&mobileredirect=true&CID=dbada3e1-3400-7f0e-b2b4-3cf9e4318e25) in Sharepoint as our running doc during relevant periodic meetings.

## Overview

This is our long-term vision to improve Data Engineering's infrastructure and operations without major disruptions to our data product releases.

This document guides our [project planning](https://github.com/orgs/NYCPlanning/projects/27/views/17) and the tasks planning [github project](https://github.com/orgs/NYCPlanning/projects/27).

## Desired state
- We want data engineering infrastructure that:
  - reduces time spent building and maintaining data pipelines
  - reduces time spent performing updates and QA of datasets
  - standardizes the approaches and code used to build datasets

- The data platform we imagine may do the following:
  - extract and store unstructured source data
  - load source data to a persistent build database
  - transform data in the build database to build data products

## Diagrams

### Desired data flow of our data platform

<a href=https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/roadmap_data_platform.png><img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/roadmap_data_platform.png" width='800'>

---
<details>
<summary>Deprecated Roadmap notes</summary>

## Overview

This is a long-term vision to improve Data Engineering's infrastructure and operations without major disruptions to our data product releases.

These ideas and notes inform some of the tasks in [our team project](https://github.com/orgs/NYCPlanning/projects/27).

## Starting state
- Our current data engineering infrastructure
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

## Desired state
- We want data engineering infrastructure that:
  - reduces time spent building and maintaining data pipelines
  - reduces time spent performing updates and QA of datasets
  - standardizes the approaches and code used to build datasets

- The data platform we imagine may do the following:
  - extract and store unstructured source data
  - load source data to a persistent build database
  - transform data in the build database to build data products

## Ideas
So far, our ideas for changes and features fall into these general buckets of work:
- refactor of data products
  - bash -> python
  - reduce inconsistencies across data products using dbt, etc
- expansion of QA tools
  - especially source data QA, but that's possibly blocked by the reworking of data library
- design of our "data platform"
  - including build engine, prod/dev environments, and maybe data storage architecture in general
- rework or replacement of data library
- use of orchestration and compute resources
  - e.g. airflow

Some things we've discussed recently and likely want to do
- for each data product, list a primary data engineer
- reclaim the term "recipe" to be a data product's build instructions
- start a Data Catalog to list and detail our data products
- ensure Data Dictionaries are defined before and are inputs to builds

## Milestones
- [x] start the mono repo
- [x] build all [primary data products](https://github.com/NYCPlanning/data-engineering/wiki/Data-Catalog#primary-data-products) in the mono repo
- [x] use some amount of common code in all builds
- [x] standardize build output folder structure in Digital Ocean
- [x] implement a Build, QA, Publish workflow for data products
- [ ] use the QA app to inspect source data
- [ ] Celebrate! 🎊
- [ ] build an MVP build database
- [ ] ...
- [ ] implement a standardized Extract and Load process
- [ ] implement a standardized Transform process
- [ ] Celebrate! 🎊
- [ ] ...
- [ ] Celebrate! 🎊
- [ ] Celebrate! 🎊

</details>

---

<details>
<summary>Whiteboard pictures</summary>

- Current state
  - ![IMG20230516171646](https://github.com/NYCPlanning/edm-overview/assets/7444289/8b495b3f-757c-4d7f-9854-5f962943255c)
- Desired state
  - ![IMG20230517170648](https://github.com/NYCPlanning/edm-overview/assets/7444289/5f55d583-8e19-4f25-a599-cae2cd2860d8)
- output folder structure
  - ![MicrosoftTeams-image](https://github.com/NYCPlanning/data-engineering/assets/7444289/a96eff67-5474-4d9f-97ad-6d6b49d1d6bf)

</details>
