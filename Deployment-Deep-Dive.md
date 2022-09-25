## Abstract
This guide provides an overview of how changes are deployed to the live website, [virginia.clubrunning.org](http://virginia.clubrunning.org).

## Overview

### 1. Changes are made
Suppose Wendy Webmaster wants to make a change to the live website, perhaps to fix a typo. She makes some changes, commits them, and pushes them to the `main` branch.

### 2. Changes are pushed to main
After pushing her changes, a GitHub Actions workflow kicks in. This workflow will activate anytime anyone pushes to `main`. This is specified by the following lines in [main.yml](../blob/main/.github/workflows/main.yml):
```
on:
  push:
    branches:
      - main
```

### 3. Workflow builds site
GitHub allocates a runner which executes the workflow in the cloud. The runner performs the following steps:

1. Checks out the latest version of the code
2. Downloads and installs NodeJS
3. Installs build dependencies for the website (see [package.json](../blob/main/package.json))
4. Builds the website with `npm run build`
5. Copies the built files from `./dist/` to the web host via FTP.

These steps are defined in [main.yml](../blob/main/.github/workflows/main.yml):
```yaml
jobs:
  web-deploy:
    name: Deploy
    runs-on: ubuntu-latest
    steps:
      - name: Checkout latest code
        uses: actions/checkout@v2.3.2
      - name: Setup NodeJS
        uses: actions/setup-node@v3
        with:
          node-version: latest
      - name: Install build dependencies
        run: npm install
      - name: Build website
        run: npm run build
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

The password is not included in `main.yml`; this would be insecure. Instead, we use a [GitHub Actions secret](https://docs.github.com/en/actions/security-guides/encrypted-secrets) called `ftp_password`. This password can be configured via the repository's Settings page.

Webmasters: if you don't have this password, reach out to your predecessor or [contact NIRCA.](https://clubrunning.org/web.php)

### 4. Changes are deployed
The FTP server is configured to immediately begin serving whichever files are placed within the directory `virginia.clubrunning.org/`. After the workflow terminates, Wendy's changes are live on the website.

