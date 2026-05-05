# Working on an issue

Issues for the current sprint can be found in the "Sprint Backlog" column (referred to in the following simply as sprint backlog) in the [feature board](https://github.com/orgs/amosproj/projects/99/views/2).

Usually, only issues in the sprint backlog can be worked on.

To start working on an issue, select it from the sprint backlog and [assign it to yourself](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/assigning-issues-and-pull-requests-to-other-github-users), then [create a development branch](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-a-branch-for-an-issue) for the issue. This development branch can then be merged later with the fix for the issue (more on that in the next section).

# Peer reviews and pull requests

Branches must (usually) be peer reviewed before getting merged.

To signalize that branch is ready for review, move its corresponding issue to the "Awaiting Review" column in the [feature board](https://github.com/orgs/amosproj/projects/99/views/2) and [create a merge request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) for said branch. Usually, a branch exists to solve an issue. In the best case scenario, the branch would pass all CI/CD pipelines.

In case a branch was worked on by a single author, the branch should be reviewed by a different person other than the author (in the best case scenario). The branch could then by merged to main. The issue must remain open and only be closed by a PO during the team meeting after ensuring that its corresponding branch meets all the issue's acceptance criteria.

A rule of thumb is: The number of issues you review in a sprint should be the same as the number of issues you've worked on. (Issues to review are in the "Awaiting Review" column of the [feature board](https://github.com/orgs/amosproj/projects/99/views/2).) 