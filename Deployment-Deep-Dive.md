## Abstract
This guide provides a deeper perspective in how changes are deployed to the live website, [virginia.clubrunning.org](http://virginia.clubrunning.org).

## Overview
We follow—at a relatively high level—how changes get from your local machine to being deployed on the website.

### 1. Changes are made
Suppose Wendy Webmaster wants to make a change to the live website, perhaps to fix a typo. She makes some changes, commits them, and eventually these changes become part of the `main` branch (either by committing directly on main, or following the [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) and merging her feature branch into `main`.)

### 2. Changes are pushed to main
After pushing her local changes or merging her feature branch, a GitHub Actions workflow kicks in. This is specified by the following lines in [main.yml](.github/workflows/main.yml):

https://github.com/uva-club-running/virginia.clubrunning.org/blob/f176bc810d5b6c926a4a0fc0a54ea816e51d0490/.github/workflows/main.yml#L1-L4