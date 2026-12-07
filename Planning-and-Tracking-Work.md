## Where we track work

To plan and track our work we use:
- [Data Engineering github project](https://github.com/orgs/NYCPlanning/projects/27)
- [Data Updates github project](https://github.com/orgs/NYCPlanning/projects/37/views/6)
- Data Engineering channel in Microsoft Teams

To coordinate cross-team work we use our github project, the [`edm-overview`](https://github.com/NYCPlanning/edm-overview/) repo, and any other repos other teams may be working in.

## Documents

We use the [DE Quarter Retro and Planning](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Quarterly%20plannings.docx?d=w6f207d5bf45a435a8d7d1fa19d9cfa57&csf=1&web=1&e=0Frzzm) doc to document goals and initiatives for each quarter of the year.

We use the [DE Data Catalog](https://nyco365.sharepoint.com/:x:/r/sites/NYCPLANNING/Shared%20Documents/Data%20Engineering/Data%20Engineering%20Data%20Catalog.xlsx?d=w044c6dbbc2e546fe962e062264e627be&csf=1&web=1&e=qFlS7g&nav=MTJfQTFfezJFQjM3QzhCLUExRkItNEM4Ny1CNEEzLTNFMjE0REY4RUY1M30) spreadsheet to document the release schedule for our data products.

We use these to align plans across the division: [GDE Roadmap](https://nyco365.sharepoint.com/sites/NYCPLANNING/itd/edm/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FNYCPLANNING%2Fitd%2Fedm%2FShared%20Documents%2FDOCUMENTATION), [ITD Projects Portfolio](https://nyco365.sharepoint.com/sites/NYCPLANNING/itd/Lists/Simplified%20Portfolio%20for%20Review/View%20by%20team.aspx), [ITD Project Intake](https://nyco365.sharepoint.com/:l:/r/sites/NYCPLANNING/electronic-submission/Lists/Project%20Intake?e=riS2S4).

## Meetings

Our periodic meetings are:
- standup on Monday/Wednesday/Friday
- biweekly sprint planning and retro
  - the first and last days a sprint
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Sprint%20plannings.docx?d=wbb6b79c4814f49be878d058f6f954138&csf=1&web=1&e=psR8TW)
- monthly roadmapping
  - the first Wednesday of a month
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Roadmap%20meetings.docx?d=wadc92334813f474fb7a6ef9817008612&csf=1&web=1&e=vwIIsr)
- quarterly retro & planning
  - during the last sprint of a quarter
  - [meeting notes](https://nyco365.sharepoint.com/:w:/r/sites/NYCPLANNING/itd/edm/Shared%20Documents/PROJECTS/DATA%20ENGINEERING/Project%20planning/DE%20Quarterly%20plannings.docx?d=w6f207d5bf45a435a8d7d1fa19d9cfa57&csf=1&web=1&e=0Frzzm)

## How we use issues

These conventions apply to issues in the [Data Engineering github project](https://github.com/orgs/NYCPlanning/projects/27).

### Issues

Non-project issues capture work that will take a sprint or two. They may have sub-issues to help break down the work involved.

Their Sprint indicates when they'll be worked on. `Next` means planned but not started, and the Sprint says when. `Backlog` issues don't have a Sprint. We plan at least the next two sprints, ideally the next four. Every issue that isn't `New` or `Backlog` has a Size.

Their Priority is relative to the other issues in the same sprint. If no sprint is assigned, it's inherited from their parent issue, or relative to the rest of the Backlog if there's no parent. An inherited Priority can be overridden to order sub-issues within a Project.

All data update issues are High priority.

### Project issues

Issues with the type `Project` capture a goal or collection of work that will take more than two sprints to complete.

They should have sub-issues to enumerate their full scope so that sub-issue progress is the measured goal progress.

Their Quarter indicates when they'll be worked on. `Next` means planned but not started, and the Quarter says when. A sprint may be assigned to indicate the target/actual completion date.

Their Priority is relative to all other open Projects.

### Triage

An issue is triaged if it has a type, status, priority, and any relevant labels.

Untriaged issues have a `New` status. An issue still in `New` after 30 days should either be triaged or closed.

### Sprints

Issues in the current sprint are planned to be completed in this sprint.

There shouldn't be any `New` or `Backlog` issues in the current sprint.

### Automated issues

Issues opened by scheduled actions are typed and labeled like any other issue (e.g. `Bug` for a `Scheduled Action Failure`, `Task` for a QA draft).

QA draft issues are sub-issues of their data update issue. The Promote to Draft action links them when it's given the data update issue's number. A new draft supersedes the previous one and any that are still open when the build is distributed should be closed.

Repeat failures of the same action are deduplicated: keep the latest open issue, note the first-seen date, and close the rest as duplicates.

### Retiring issues

An issue with no activity for 12 months that isn't a Project or a sub-issue of one should be closed as "not planned".
