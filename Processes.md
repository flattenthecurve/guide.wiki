# Processes for getting things done
This page describes the current processes we have defined to get things done. Please follow this as best as you can and if something is not clear or satisfactory, ask the relevant [team lead](https://github.com/flattenthecurve/guide/wiki/Teams)

## Getting new content up
1. Anybody can submit a content suggestion or change request via a ticket [here](https://github.com/flattenthecurve/guide/issues/new/choose). This is open to the general public.
2. Volunteers who were onboarded to the collective's Slack can also join `#english-content` and suggest new content, please refer to our [editorial guidelines](https://github.com/flattenthecurve/guide/wiki/Editorial-Guidelines) before to speed up the process.
3. [#Reviewers](https://github.com/flattenthecurve/guide/wiki/Teams#content) will pick-up the content suggestions both from GitHub issues and #english-content and prioritize according to this [criteria](https://github.com/flattenthecurve/guide/wiki/Criteria-for-triaging-content-requests)
4. [#Reviewers] will ask [`#information-arch`] where to add the content if it's not an existing section.
5. [#Reviewers] can create or modify the content themselves ([instructions](https://github.com/flattenthecurve/guide/blob/master/CONTRIBUTING.md#how-to-suggest-an-update-or-change)) or ask the [Tech team](https://github.com/flattenthecurve/guide/wiki/Teams#tech-team) for help.
6. Once the PR is ready to be merged, 2 #Reviewers are needed to approve it.
7. When the PR is approved, deployment happens automatically to the live website and the new content is sent to [Localize for translation](https://github.com/flattenthecurve/guide/wiki/Content-translation).

## Adding content to RESOURCES page
[Our resources page](http://flattenthecurve.com/resources) should act as a public repository of useful and interesting resources that we know of.

Public can use [this form](https://forms.gle/2zi67brmMZ7byCvb8) to let us know about interesting content. When we receive new submission, we will get automatic notification in the Slack channel #resources.

At this point, human content reviewers should:
1. [Open the spreadsheet](https://docs.google.com/spreadsheets/d/1QSQgxceR8BL03qsR-GY8bw4tsdsx30kovU7wVXPUcxo/edit) with the form submissions.
2. Copy the relevant data to the _Approved Resources_ tab
3. Manually run `_scripts/import_resources.sh` to regenerate contents of `_resources/`, prepare Pull request and have it approved and merged.

Steps (2) and (3) do not need to be coupled and can be performed by different individuals. We expect that eventually we will run (3) by automation.
