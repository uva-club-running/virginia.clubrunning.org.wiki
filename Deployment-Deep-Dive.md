## Abstract
This guide provides a deeper perspective in how changes are deployed to the live website, [virginia.clubrunning.org](http://virginia.clubrunning.org).

## Overview
We follow—at a relatively high level—how changes get from your local machine to being deployed on the website.

### 1. Changes are made
Suppose Wendy Webmaster wants to make a change to the live website, perhaps to fix a typo. She makes some changes, commits them, and eventually these changes become part of the `main` branch (either by committing directly on main, or following the [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) and merging her feature branch into `main`.)

### 2. Changes are pushed to main
After pushing her local changes or merging her feature branch, a GitHub Actions workflow kicks in. This workflow will activate anytime anyone pushes to `main`. This is specified by the following lines in [main.yml](https://github.com/uva-club-running/virginia.clubrunning.org/blob/f176bc810d5b6c926a4a0fc0a54ea816e51d0490/.github/workflows/main.yml#L1-L4):

```yaml
on:
  push:
    branches:
      - main
```

### 3. Workflow builds site
GitHub automatically allocates a runner—some virtual machine that will execute workflows on our behalf. The workflow specifies that the runner will:

1. Checks out the latest version of the code.
2. Download/install NodeJS
3. Install build dependencies for the website. (Specified in [package.json](package.json))
4. Build the website with `yarn run build`
5. Copy the built files from `./dist` (the build output directory) to the remote server via FTP.

You can see the corresponding specification in [main.yml](https://github.com/uva-club-running/virginia.clubrunning.org/blob/f176bc810d5b6c926a4a0fc0a54ea816e51d0490/.github/workflows/main.yml#L7-L27):
```yaml
jobs:
  web-deploy:
    name: Deploy
    runs-on: ubuntu-latest
    steps:
      - name: Checkout latest code
        uses: actions/checkout@v2.3.2
      - name: Setup NodeJS
        uses: actions/setup-node@v2
      - name: Install build dependencies
        run: yarn install --prod=false
      - name: Build website
        run: yarn run build
      - name: Sync files
        uses: SamKirkland/FTP-Deploy-Action@4.0.0
        with:
          server: virginia.clubrunning.org
          username: virgrun
          password: ${{ secrets.ftp_password }}
          local-dir: ./dist/
          server-dir: ./virginia.clubrunning.org/
```

The [FTP Deploy Action](https://github.com/SamKirkland/FTP-Deploy-Action) accepts some configuration parameters, including the source/destination directories for the site content, and the authentication information for the website.

The password is not included in `main.yml`; this would be blatantly insecure. Instead, we use a [GitHub Actions secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets) called `ftp_password`. This password can be configured via the repository's Settings page.

The original value for this password was just handed down to me; if it ever stops working, or you want to change anything about the hosting configuration, you will probably need to [contact NIRCA.](https://clubrunning.org/web.php)

### 4. Changes are deployed
The FTP server hosted at `virginia.clubrunning.org` was provided by NIRCA, and is configured to immediately begin serving whichever files are placed within the directory `virginia.clubrunning.org/`. So after the workflow terminates, Wendy's changes are live on the website.

