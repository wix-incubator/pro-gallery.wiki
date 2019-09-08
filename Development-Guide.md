# Development Guide

## Local Environment

1. *Clone the repo:* `git clone git@github.com:wix-incubator/pro-gallery.git`
2. *Install `lerna`:* `npm i -g lerna`
3. *Install Dependencies:* `lerna bootstrap --hoist`
4. *Run the packages:* `lerna run --parallel start`

The playground will open in `localhost:3000`, linked to a local instance of the gallery and layout.

## Committing Changes
Commit messages should be formatted according to the [Conventional Commits](https://www.conventionalcommits.org) methodology. 
```
[package] type (optional scope): description
```
*package:* `gallery` / `playground` / `layouts`
*type:* `fix` / `improve` / `feature` / `BREAKING CHANGE`

## Releasing a Version
Releasing a new version is done via the main library using one of the following commands:
`npm run patch` / `npm run minor` / `npm run major`

Usually, fixes and improvements are patches, new features are minor versions and breaking changes are major versions.