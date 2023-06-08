# Roadmap [6/1/2023 draft]

## Short-term Plan
1. create an issue for and start the first milestone (mono repo)
2. copy high priority dataset code into mono repo
3. abstract out common functionality
4. discuss and decide on Milestones

## Milestones
- [ ] create a mono repo with minimal file structure
- [ ] build new Extract and Load process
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

## Whiteboard images
- Current state
  - ![IMG20230516171646](https://github.com/NYCPlanning/edm-overview/assets/7444289/8b495b3f-757c-4d7f-9854-5f962943255c)
- Desired state
  - ![IMG20230517170648](https://github.com/NYCPlanning/edm-overview/assets/7444289/5f55d583-8e19-4f25-a599-cae2cd2860d8)

***

# Data product details

Name | Acronym | Repo URL | Wiki URL | Wiki | About | Data Dictionary
-- | -- | -- | -- | -- | -- | --
Primary Land Use Tax Lot Output | PLUTO | https://github.com/NYCPlanning/db-pluto | https://github.com/NYCPlanning/db-pluto/wiki | ✅ | ✅ | ✅
City Owned and Leased Properties Database | COLP | https://github.com/NYCPlanning/db-colp | https://github.com/NYCPlanning/db-colp/wiki | ✅ | ✅ | ✅
Facilities Database | FacDB | https://github.com/NYCPlanning/db-facilities | https://github.com/NYCPlanning/db-facilities/wiki | ✅ | ✅ | ✅
Developments Database | DevDB | https://github.com/NYCPlanning/db-developments | https://github.com/NYCPlanning/db-developments/wiki | ✅ | ✅ | ✅
Zoning Tax Lots Database | ZTLDB | https://github.com/NYCPlanning/db-zoningtaxlots | https://github.com/NYCPlanning/db-zoningtaxlots/wiki | ✅ | ✅ | ✅
Capital Projects Database | CPDB | https://github.com/NYCPlanning/db-cpdb | https://github.com/NYCPlanning/db-cpdb/wiki | ✅ | ✅ | ✅
Population Factfinder (ACS) | ACS | https://github.com/NYCPlanning/db-acs | https://github.com/NYCPlanning/db-acs/wiki |   |   |  
Population Factfinder (Decennial) | Decennial | https://github.com/NYCPlanning/db-decennial | https://github.com/NYCPlanning/db-decennial/wiki |   |   |  
Community Board Budget Requests Spatial Database. | CBBR | https://github.com/NYCPlanning/db-cbbr | https://github.com/NYCPlanning/db-cbbr/wiki |   |   |  
Known Projects Database | KPDB | https://github.com/NYCPlanning/db-knownprojects | https://github.com/NYCPlanning/db-knownprojects/wiki | ✅ | ✅ | ✅
Melissa | Melissa | https://github.com/NYCPlanning/db-melissa | https://github.com/NYCPlanning/db-melissa/wiki |   |   |  
Community Development Block Grants Database | CDBG | https://github.com/NYCPlanning/db-cdbg | https://github.com/NYCPlanning/db-cdbg/wiki |   |   |  
Community Profiles | CDProfiles | https://github.com/NYCPlanning/db-community-profiles | https://github.com/NYCPlanning/db-community-profiles/wiki | ✅ | ✅ | ✅
CEQR app data | CEQR | https://github.com/NYCPlanning/ceqr-app-data | https://github.com/NYCPlanning/ceqr-app-data/wiki | ✅ | ✅ | ✅

***

# Documentation site
- [link](https://nycplanning.github.io/data-engineering-doc/#/)
- [repo](https://github.com/NYCPlanning/data-engineering-doc)
