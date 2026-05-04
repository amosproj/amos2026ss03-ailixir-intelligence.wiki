# Introduction

A sprint release candidate is a Github release that is published before the team meeting at the end of a sprint, showcasing the value increments added during the sprint.

A sprint release is a Github release that is published after the team meeting at the end of a sprint, usually matching the sprint release candidate but can be different to it.

# Building a release

To build a release, run the "Build Mobile Frontend" workflow in the "Actions" tab of the Github repository. Detailed instructions can be found here: https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow

As a result, two zipped files will be created, one with an Android build of the app, the other with an unsigned iOS build. These can be downloaded from the "Actions" tab. Detailed instructions for downloading Github Action artefacts: https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts

The zipped files' contents can be uploaded to a release (candidate) as detailed in the next section.

# Publishing a Github release

Instructions can be found here: https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release

Note however, that certain release tags must be used ("sprint-XX-release-candidate" or "sprint-XX-release"). The artefacts build in the previous section can also be uploaded to the release.
