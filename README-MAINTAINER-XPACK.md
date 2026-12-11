[![license](https://img.shields.io/github/license/xpack-3rd-party/raspberrypi-pico-sdk-xpack)](https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack/blob/xpack/LICENSE)
[![CI on Push](https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack/actions/workflows/CI.yml/badge.svg)](https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack/actions/workflows/CI.yml)
[![GitHub issues](https://img.shields.io/github/issues/xpack-3rd-party/raspberrypi-pico-sdk-xpack.svg)](https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack/issues/)
[![GitHub pulls](https://img.shields.io/github/issues-pr/xpack-3rd-party/raspberrypi-pico-sdk-xpack.svg)](https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack/pulls)

# Maintainer info

## Project repository

The project is hosted on GitHub:

- <https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack.git>

To clone the stable branch (`xpack`), run the following commands in a
terminal (on Windows use the _Git Bash_ console):

```sh
rm -rf ~/Work/xpack-3rd-party/raspberrypi-pico-sdk-xpack.git && \
mkdir -p ~/Work/xpack-3rd-party && \
git clone \
  https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack.git \
  ~/Work/xpack-3rd-party/raspberrypi-pico-sdk-xpack.git
```

For development purposes, clone the development branch (`xpack-development`):

```sh
rm -rf ~/Work/xpack-3rd-party/raspberrypi-pico-sdk-xpack.git && \
mkdir -p ~/Work/xpack-3rd-party && \
git clone \
  --branch xpack-development \
  https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack.git \
  ~/Work/xpack-3rd-party/raspberrypi-pico-sdk-xpack.git
```

## Prerequisites

A recent [xpm](https://xpack.github.io/xpm/), which is a portable
[Node.js](https://nodejs.org/) command line application.

## How to make new releases

### Release schedule

There are no fixed releases, the project aims to follow the upstream releases.

### Check Git

In the `xpack-3rd-party/raspberrypi-pico-sdk-xpack` Git repo:

- switch to the `xpack-development` branch
- if necessary, rebase `xpack-development` on top of the `xpack` branch

There is no need to add a tag here; it will be added when the release is created.

### Increase the version

Determine the upstream version (like `2.3.0`)

- <https://github.com/raspberrypi/pico-sdk>

Update the`package.json` file; add an extra digit in the
pre-release field, and initially also add `.pre`,
for example `2.3.0-6.pre`.

### Fix possible open issues

Check GitHub issues and pull requests:

- <https://github.com/xpack-3rd-party/raspberrypi-pico-sdk-xpack/issues/>

and fix them; assign them to a milestone (like `2.3.0-6`).

### Update `README-MAINTAINER-XPACK.md`

Update the following files to reflect the changes
related to the new version:

- `README-MAINTAINER-XPACK.md`
- `README.md`

### Update `CHANGELOG-XPACK.md`

- open the `CHANGELOG-XPACK.md` file
- check if all previous fixed issues are in
- add a new entry like _* v2.3.0-6_
- commit with a message like _prepare v2.3.0-6_

### Push changes

- commit and push

### Publish on the npmjs.com server

- select the `xpack-development` branch
- commit all changes
- `npm pack` and check the content of the archive, which should list
  only `package.json`, `README.md`, `LICENSE`, `CHANGELOG-XPACK.md`,
  the `doxygen-awesome-*.js` and `doxygen-custom/*` files;
  possibly adjust `.npmignore`
- `npm version 2.3.0-6`
- push the `xpack-development` branch to GitHub
- the `postversion` npm script should also update tags via `git push origin --tags`

### Publish

- `npm login`
- `npm publish --tag test` (use `npm publish --access public --tag test` when
  publishing for the first time)

The version is visible at:

- <https://www.npmjs.com/package/@xpack-3rd-party/raspberrypi-pico-sdk?activeTab=versions>

### Update the repo

When the package is considered stable:

- with a Git client (VS Code is fine)
- rebase `xpack` on top of `xpack-development`
- push to GitHub
- select `xpack-development`

### Tag the npm package as `latest`

When the release is considered stable, promote it as `latest`:

- `npm dist-tag ls @xpack-3rd-party/raspberrypi-pico-sdk`
- `npm dist-tag add @xpack-3rd-party/raspberrypi-pico-sdk@2.3.0-6 latest`
- `npm dist-tag ls @xpack-3rd-party/raspberrypi-pico-sdk`
