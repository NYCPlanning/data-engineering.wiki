## dbt
See dbt's own [style guide](https://docs.getdbt.com/best-practices/how-we-style/0-how-we-style-our-dbt-projects) for reference

### Model Folders/File Structure
We largely follow dbt's conventions but don't love the term "marts" for product/output tables, so we have
- staging
- intermediate
- product

I'm going to describe them out of order of "operation" but in order of simplicity instead.

**product**s are output tables. They often have columns renamed for the purpose of business users. Any and every table that is exported and packaged as part of a build should be defined here

**staging** largely follows [dbt](https://docs.getdbt.com/best-practices/how-we-structure/2-staging)'s idea - any preprocessing step that **does not join other tables** and does relatively simple operations on data **without fundamentally changing the structure of the data** can be a staging table. Every data source should have a staging table.