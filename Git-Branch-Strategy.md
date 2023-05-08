## Purpose

This document outlines the recommended Git branching strategy for projects within BHSL. This strategy is defined by 3 central branch types including the main branch, the develop branch, and issue/feature branches. This strategy ensures that code changes are reviewed and merged seamlessly into the main codebase while maintaining a clear version history.

### Before you continue
The guide below is intended for those that are already familiar with basic Git and Github principles. If you are new to Github, please review the [Github Flow](https://docs.github.com/en/get-started/quickstart/github-flow) and the rest of the documentation in [Github's Quickstart guide](https://docs.github.com/en/get-started/quickstart/hello-world) before you continue to read.

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default' , 'themeVariables': {
		  'git0': '#1c304a',
		  'git1': '#046b99',
		  'git2': '#00cfff',
		  'git3': '#0060ff',
		  'git4': '#00ffff',
		  'git5': '#ffff00',
		  'git6': '#ff00ff',
		  'git7': '#00ffff'
   } } }%%
gitGraph
   commit
   commit
   branch develop
   checkout develop
   commit
   branch 9-fix-white-noise-stimulus
   checkout 9-fix-white-noise-stimulus
   commit
   commit
   checkout develop
   merge 9-fix-white-noise-stimulus
   commit
   commit
   branch 21-add-button-to-start-menu
   checkout 21-add-button-to-start-menu
   commit
   commit
   commit
   checkout develop
   merge 21-add-button-to-start-menu
   commit
   checkout main
   merge develop
   commit
   commit
```

## Main Branch

The main branch represents the production-ready codebase and is never directly modified. This branch should only contain code that has been thoroughly tested and reviewed. The main branch should always reflect the current state of the deployed code.

## Develop Branch

The develop branch is the central branch for code integration. All development work should be merged into this branch. The develop branch should be considered the latest development version and should always be kept in a stable state. Developers should create issue/feature branches from the develop branch.

## Issue/Feature Branches

Issue/feature branches are created from the develop branch and are used to implement specific features or address specific issues. Each issue/feature branch should have a descriptive name that indicates its purpose. The branch name should always be preceded by the issue number to which the branch corresponds. For example, if a developer is fixing a bug with the code that maintains audio stimulus presentation based off of issue #13, the branch name could be "13-fix-stimulus-presentation". 

### To create an issue/feature branch:

1. Navigate to the Issues tab in the GitHub repository.
2. Click on the issue that you want to work on.
3. Click on the "Create branch" button in the top right corner of the issue page.
4. Give your branch a descriptive name that indicates the issue or feature you are working on.
5. Click on the "Create branch" button to create the branch.

Once the work on the issue/feature is complete, the developer should create a pull request to merge the changes back into the develop branch. The pull request should be reviewed and approved by at least one other team member before being merged.

### To create a pull request:

Issue/feature branches are merged back into the develop branch using a pull request. To create a pull request for an issue branch merge, follow these steps:

1. Navigate to the GitHub repository and switch to the branch you want to merge.
2. Click on the "New pull request" button.
3. Select the target branch, which should be the develop branch.
4. Review the changes in the pull request, making sure that they only include the changes related to the issue or feature being addressed.
5. Add a clear and descriptive title to the pull request that summarizes the changes being made.
6. Write a detailed description of the changes, including any necessary context or explanation.
7. Add any relevant labels, such as "bug fix" or "feature".
8. Assign the pull request to a team member who will review and approve the changes.
9. Wait for the review and approval of the pull request before merging the changes into the develop branch.

Once the pull request is approved, the changes will be merged into the develop branch and the issue/feature branch can be safely deleted.

## Additional Resources

- [*Github Docs: Creating an issue*](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue)
- [*Github Docs: Creating a branch to work on an issue*](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-a-branch-for-an-issue)
- [*Github Docs: Creating a pull request*](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)