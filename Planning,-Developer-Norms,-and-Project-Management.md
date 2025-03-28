## Planning and tracking work

Our [github project](https://github.com/orgs/NYCPlanning/projects/27) reflects our data updates, projects, and timelines. It focuses on issues rather than PRs.

To plan and track our work we use:
- Data Engineering [github project](https://github.com/orgs/NYCPlanning/projects/27)
- Data Updates [github project](https://github.com/orgs/NYCPlanning/projects/37/views/6)
- Data Engineering channel in Microsoft Teams

When we plan to work on something that will require multiple issues, we use a project issue as a home base for discussions and tracking of those smaller tasks.

To coordinate cross-team work we use our github project, the [`edm-overview`](https://github.com/NYCPlanning/edm-overview/) repo, and any other repos other teams may be working in.

## Documents

> [!WARNING]
> This section must be updated to reflect new planning/retro approach, our quarterly planning, and relevant docs.

We use the [DE Data Catalog](https://nyco365.sharepoint.com/:x:/r/sites/NYCPLANNING/Shared%20Documents/Data%20Engineering/Data%20Engineering%20Data%20Catalog.xlsx?d=w044c6dbbc2e546fe962e062264e627be&csf=1&web=1&e=qFlS7g&nav=MTJfQTFfezJFQjM3QzhCLUExRkItNEM4Ny1CNEEzLTNFMjE0REY4RUY1M30) excel file in SharePoint to document the release schedule for our data products.

We use the [DE Goals and Projects](https://nyco365.sharepoint.com/:x:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/PROJECT%20PLANNING/DE%20Projects%20by%20year.xlsx?d=wf9ab3db6a20548f4bec2e9283b86fb01&csf=1&web=1&e=Q0khf8&nav=MTVfezA3NUJDNTBDLTdDN0YtNDA0NC04Q0NBLTU2RjFENkE2NTZFN30) excel file in SharePoint to plan work for the year.

We use the [GDE Strategic Planning](https://nyco365-my.sharepoint.com/personal/adoyle_planning_nyc_gov/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fadoyle%5Fplanning%5Fnyc%5Fgov%2FDocuments%2FADMIN&view=0) diagrams in Sharepoint to align quarterly plans across GDE teams.

We use the [ITD Projects Portfolio](https://nyco365.sharepoint.com/sites/NYCPLANNING/itd/Lists/Simplified%20Portfolio%20for%20Review/View%20by%20team.aspx) in Sharepoint to align plans across the division.

## Meetings

> [!WARNING]
> This section must be updated to reflect new planning/retro approach, our quarterly planning, and relevant docs.

Our periodic meetings are:
- daily standup
- biweekly sprint retro & planning
  - during the first standup of the sprint
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Sprint%20plannings.docx?d=wbb6b79c4814f49be878d058f6f954138&csf=1&web=1&e=psR8TW)
- biweekly roadmapping
  - the first Wednesday of a sprint
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Roadmap%20meetings.docx?d=wadc92334813f474fb7a6ef9817008612&csf=1&web=1&e=vwIIsr)
- quarterly retro & planning
  - the week before the last sprint of a quarter
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Quarterly%20plannings.docx?d=w6f207d5bf45a435a8d7d1fa19d9cfa57&csf=1&web=1&e=0Frzzm)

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

Implement changes as needed, re-request final review (from same reviewer) after significant changes, and merge to main when the PR is approved! 🎉
