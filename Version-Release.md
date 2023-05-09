## Purpose
This document outlines the steps that can be taken to prepare a new patch release on a GitHub repository where pull requests from the develop branch to the main branch contribute to a changelog and the official notes of the version release. The process follows semantic versioning and ensures that the release process is well-documented and transparent.

## Semantic Versioning

Semantic versioning is a standard for versioning software releases. It consists of three parts: major version, minor version, and patch version. 

| Version | Description |
|---------|-------------|
|**Major**| indicates a significant change that is not backward compatible |
|**Minor** | indicates new features that are backward compatible |
|**Patch** | indicates bug fixes and minor improvements |

### Let's see an example

Here's an example of semantic versioning for a software that manages digital signal processing and plays varied audio output from a sound field. Assume that we start with an initial version of 1.0.0.

1. A major version release (e.g., version 2.0.0) might include significant changes to the software's functionality, such as adding new features or altering the way it processes audio. For instance, the software might introduce support for new audio formats or change the way it applies filters to sound signals.

2. A minor version release (e.g., version 1.1.0) might include smaller changes that don't fundamentally alter the software's functionality, such as bug fixes or performance improvements. For example, the software might resolve an issue with artifacts within the playback audio (i.e., cracking, hissing, buzzing, etc.) or improve its compatibility with certain hardware devices.

3. A patch release (e.g., version 1.0.1) typically includes minor bug fixes or security updates that don't change the software's functionality. For instance, the software might fix a bug that caused it to crash when certain settings were selected or address a security vulnerability in its audio drivers.

## Creating a Patch Release

To create a patch release on GitHub, follow these steps:

1. Check out the latest commit on the main branch.
2. Create a new branch from the main branch, named "release/vX.Y.Z", where "X.Y.Z" is the version number.
3. Update the changelog file with a summary of all the changes made since the last release.
4. Update the version number in the project's configuration file.
5. Commit the changes and push the branch to the GitHub repository.
6. Create a pull request from the release branch to the main branch.
7. Review the changes made in the pull request, making sure that they include all the necessary changes and that the changelog file is up to date.
8. Approve the pull request and merge it into the main branch.
9. Once the pull request is merged, create a new release on GitHub and include the changelog file and release notes.
10. Publish the new release and notify users of the new version.

## Additional Resources

- For more information on Semantic Versioning, please review the [semver.org](https://semver.org/) website.
- [*Github Docs: Managing releases in a repository*](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- Free Self-Paced Course on: [*Create a release based workflow*](https://github.com/skills/release-based-workflow)

