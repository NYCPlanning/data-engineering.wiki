# Data Product Update Workflow

Describes the lifecycle of a data product release from source data update through public distribution.

<a href="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/workflow_product_build.drawio.png">
  <img src="https://github.com/NYCPlanning/data-engineering/blob/main/docs/diagrams/workflow_product_build.drawio.png" width="1000">
</a>

## Stages

### 1. Ingest & Build
Create a data update issue from the product's update template to track the release. Update source data as needed, then run a build. The build output is archived in the `build` folder in S3.

### 2. Internal QA → Draft
DE reviews the build and addresses:
- All open sub-issues of the data update issue (including those filed by GIS or domain stakeholders)
- Any failed automated QA checks (refer to data check descriptions for context)
- QA Streamlit page checks

Once resolved, promote the build to the `draft` folder in S3 with the Promote to Draft action. Pass the data update issue's number as `data_update_issue`. The action opens a QA issue for the draft and makes it a sub-issue of the data update issue. This starts QA by domain experts.

### 3. GIS Team Review (for applicable products)
1. Add the yellow "GIS" label to the data update issue, and assign the draft's QA issue to all GIS team members.
2. GIS conducts review and records results in the QA issue, then closes it regardless of outcome.
3. If the draft passes: promote to `publish` folder. If it fails: rebuild and promote a new draft, which opens a new QA issue.

### 4. Publish
Promote the approved draft to the `publish` folder in S3 for distribution. Close any QA issues still open for this release.

## Notes

- **PLUTO Minor** is an exception: GIS builds PLUTO Minor and promotes it to `drafts` directly via the [Zoning Tax lots DataLoading](https://github.com/NYCPlanning/data-engineering/actions/workflows/zoningtaxlots_dataloading.yml) action. A QA issue is created automatically.
- GIS team reference: [Open Data Update Cycle Instructions](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/DOCUMENTATION/GIS/Open%20Data%20Update%20Cycle%20Instructions.docx?d=wfe79c434743f4847b56bd1603963c243&csf=1&web=1&e=H5jPsj) (SharePoint)
