This document outlines the recommended Git branching strategy for projects within BHSL. This strategy is defined by 3 central branch types including the main branch, the develop branch, and issue/feature branches. This strategy ensures that code changes are reviewed and merged seamlessly into the main codebase while maintaining a clear version history.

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

## Additional Resources

- [*Github Docs: Creating an issue*](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue)
- [*Github Docs: Creating a branch to work on an issue*](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-a-branch-for-an-issue)