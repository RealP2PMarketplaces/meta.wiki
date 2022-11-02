# Contributing to Visual Studio Code
There are many ways to contribute to the project: resolving todos, reporting issues, and creating suggestions.

After cloning and building the repo, check out the [issues list](https://github.com/RealP2PMarketplaces/meta/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue). Issues labeled [`help wanted`](https://github.com/RealP2PMarketplaces/meta/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) are good issues to submit a PR for. Issues labeled [`good first issue`](https://github.com/RealP2PMarketplaces/meta/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes, or if the issue is already assigned to a specific month milestone, please discuss with the assignee of the issue first before starting to work on the issue.

## Prerequisites
In order to download necessary tools, clone the repository, you need network access.

You'll need the following tools:
- [Git](https://git-scm.com)

<!--
## Enable Commit Signing
Follow the [Commit Signing](https://github.com/RealP2PMarketplaces/meta/wiki/Commit-Signing) guide.
-->


### Getting the sources

First, fork the repository so that you can make a pull request. Then, clone your fork locally:

```
git clone https://github.com/<<<your-github-account>>>/meta.git
```

Occasionally you will want to merge changes in the upstream repository (the official code repo) with your fork.

```
cd meta
git checkout main
git pull https://github.com/RealP2PMarketplaces/meta.git main
```

Manage any merge conflicts, commit them, and then push them to your fork.

<!--
**Note**: The `meta` repository contains a collection of GitHub Actions that help us with triaging issues. As you probably don't want these running on your fork, you can disable Actions for your fork via `https://github.com/<<Your Username>>/meta/settings/actions`.
-->

<!--
### Unit Testing
Run the tests directly from a terminal by running `./scn Windows)
-->
## Pull Requests
<!--
Before we can accept a pull request from you, you'll need to sign a [[Contributor License Agreement (CLA)|Contributor-License-Agreement]]. It is an automated process and you only need to do it once.
-->

To enable us to quickly review and accept your pull requests, always create one pull request per issue and [link the issue in the pull request](https://github.com/blog/957-introducing-issue-mentions). Never merge multiple requests in one unless they have the same root cause. Be sure to follow our [[Coding Guidelines|Coding-Guidelines]] and keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.

### Where to Contribute
Check out the [full issues list](https://github.com/RealP2PMarketplaces/meta/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue) for a list of all potential areas for contributions. Note that just because an issue exists in the repository does not mean we will accept a contribution to the core editor for it.

To improve the chances to get a pull request merged you should select an issue that is labelled with the [`help-wanted`](https://github.com/RealP2PMarketplaces/meta/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) or [`bug`](https://github.com/RealP2PMarketplaces/meta/issues?q=is%3Aopen+is%3Aissue+label%3A%22bug%22) labels. If the issue you want to work on is not labelled with `help-wanted` or `bug`, you can start a conversation with the issue owner asking whether an external contribution will be considered.

To avoid multiple pull requests resolving the same issue, let others know you are working on it by saying so in a comment.

### Spell check errors

## Suggestions
We're also interested in your feedback. You can submit a suggestion or feature request through the issue tracker. To make this process more effective, we're asking that these include more information to help define them more clearly.

## Translations


## Discussion Etiquette
In order to keep the conversation clear and transparent, please limit discussion to English and keep things on topic with the issue. Be considerate to others and try to be courteous and professional at all times.

