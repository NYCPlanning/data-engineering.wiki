## NYC Planning

The [Department of City Planning](https://www.nyc.gov/site/planning/about/department.page) (DCP) is New York City’s primary land use agency and is instrumental in designing the City’s physical and socioeconomic framework. DCP’s ambition is to make all of New York a better place to live, to maintain what works, and improve what doesn’t.

## About us

Data Engineering is a team within DCP’s Geographic Data and Engineering (GDE) group.

We are passionate about data, and everything associated with it, from how it’s created and documented to how it’s shared and used. We believe that data are foundational and we’re excited to bring data to the forefront at NYC Planning.

As data engineers we develop data products. We’re responsible for creating new databases and modernizing the creation of existing datasets, such as NYC’s definitive tax lot dataset (aka PLUTO), for NYC Planning.

The data we produce are used by planners and civic technologists alike in analyses, which help inform decisions that ultimately shape NYC. Our data products also power downstream applications, such as NYC’s Zoning and Land Use Map, used by planners, policy makers, and the public. Therefore, it’s imperative that we publish data and supporting documentation of the highest quality.

Email: DataEngineering_DL@planning.nyc.gov

## Our mission

### Product

Create and release **high quality public datasets** about NYC

### Operation

Build highly **transparent and automated** data pipelines using **open source technologies**

### Ecosystem

Offer more than just data, but also comprehensive **documentation and metadata**

### Community

**Bring people together** across teams and agencies to share data and to learn from each other

## Data Platform

<a href=https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/data_platform.drawio.png><img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/data_platform.drawio.png" width='1000'>

## Building data products

We use github actions to build data products.

Builds expect all source data to be extracted to our S3 bucket named `edm-recipes`. We use [`db-data-library`](https://github.com/NYCPlanning/db-data-library) to do those extractions.

Runs of our primary build action are [here](https://github.com/NYCPlanning/data-engineering/actions/workflows/build.yml).

For some data products, we use our [Data Engineering QA website](https://de-qaqc.nycplanningdigital.com) to review build outputs.

### Steps

<a href=https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/workflow_product_build.drawio.png><img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/workflow_product_build.drawio.png" width='1000'>