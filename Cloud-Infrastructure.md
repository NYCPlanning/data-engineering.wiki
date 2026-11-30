Essentially all of our cloud resources are hosted on [Digital Ocean](https://www.digitalocean.com/) (DO).

Breaking our cloud resources into various categories, this is an inventory of our cloud resources

## Applications

We use Digital Ocean to host our [DE Tools](https://de-qaqc.nycplanningdigital.com): a collection of applications to build, QA, and explore our team's data. We plan to host it on Azure. 
- [QA App](https://de-qaqc.nycplanningdigital.com/qaqc/?page=Home) to review drafts of data updates
  - We've started deploying our [QA App in Azure](https://de-tools.itd-data.dcp.nycnet/) and will soon deprecate the Digital Ocean version
- [in-progress] Dagster Server to orchestrate data pipelines
- [in-progress] Notebook Server to use `marimo` notebooks and apps

> [!IMPORTANT]
> DE Tools is password-protected and only accessible from specific IP addresses within CityNet (e.g. DCP's network). Contact Data Engineering for login details.

## Storage

We use [DO Spaces](https://try.digitalocean.com/cloud-storage/?utm_campaign=amer_brand_kw_en_cpc&utm_adgroup=digitalocean_spaces_exact&_keyword=digital%20ocean%20spaces&_device=c&_adposition=&utm_content=conversion&utm_medium=cpc&utm_source=google&gad_source=1&gclid=EAIaIQobChMI-Jfu4_TOhgMVc2hHAR0L8gaWEAAYASAAEgID8fD_BwE) for cloud object/file storage. This is effectively AWS S3 (it even uses the same API and is likely just S3 under the hood). We have two main buckets here
- [`edm-recipes`](https://github.com/NYCPlanning/data-engineering/wiki/edm%E2%80%90recipes) is our "data lake" and long term store for data. All source data we ingest is stored and versioned here, and never deleted. Once product builds are complete, they are archived here as well. The recipes bucket supplies (almost) all source data for product builds, and we have a python api for things like pulling a dataset, finding available versions of a dataset, etc
- [`edm-publishing`](https://github.com/NYCPlanning/data-engineering/wiki/edm%E2%80%90publishing) is where we dump outputs of product builds, make them available for other teams, and eventually package and distribute from. It's a bit of a long term store as well, with our historical build outputs for all versions of each data product we produce. The difference being here has the whole data product "package" - outputs in various formats, multiple datasets per product, etc - while any archived dataset in recipes is much more regular and tabular, intended to be treated closer to a database than `publishing` which is more focused on, well, publishing.
- `edm-inbox` is a bucket that we dump raw data into. We're phasing this out
- `edm-distributions` has been scrapped in favor of handling packaging/distribution in `edm-publishing`

## Database
A database obviously has both storage and compute resources, but is a bit of its own entity and we use it much differently than our other storage, hence it having its own section.

We have a single persisted database cluster named [`edm-data`](https://github.com/NYCPlanning/data-engineering/wiki/edm%E2%80%90data), a PostgreSQL cluster on DO. We do not use it for any real persisted storage, but rather use it as an engine for builds/transformation. PostGIS has long been one of the more mature and accessible tools for geospatial transformations, hence most of our transformation logic is written in PostgreSQL. So for a standard build, data is grabbed from our long-term data store (`edm-recipes`) and loaded into this database, and then our transformation logic runs on this database. Once a build is complete (all transformations have been run), exports are produced from this database/schema and dumped back to file storage (`edm-publishing`). Everything in the database is somewhat transient, but while we're in a build cycle (QAing data, etc), the intermediate tables (as well as source and output tables) are persisted and available, which are useful in debugging anything that might have gone wrong with a build and running tests.

## Compute

As far as our builds go, we don't actually have managed computing resources. We (ab)use [GitHub Actions](https://docs.github.com/en/actions) to run our builds. These GitHub-hosted runners are spun up when jobs are run, and are capable of pulling a docker image to run a set of commands in a container. We use this with a relatively simple set of commands - load secrets, "plan" a build, load data into the production database, run a build, export outputs.

We do have a single cloud vm, a DO "Droplet". This hosts a streamlit app which we use to QA the outputs of our builds. 

## Diagram

The diagram below is the data flow for our data updates.

<a href=https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/data_platform.drawio.png><img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/data_platform.drawio.png" width='1000'>

The diagram below is our current architecture using Digital Ocean.

<a href=https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/digital_ocean_architecture_simple.drawio.png><img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/digital_ocean_architecture_simple.drawio.png" width='1000'>

The diagram below is our design of planned architecture using Azure.

<a href=https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/azure_architecture_simple.drawio.png><img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/azure_architecture_simple.drawio.png" width='1000'>