This page lists the program/dependencies Awesomeshot needs to run.

## Table of Contents

- [Required dependencies](#required-dependencies)
- [Installation dependencies](#installation-dependencies)

## <a name="required-dependencies"></a>Required dependencies

- [**Termux:API**](https://f-droid.org/en/packages/com.termux.api/)
  - Application must be installed, this program call some API from Termux like `termux-media-scan` and `termux-open`
- Packages
  - `termux-api`
  - `imagemagick`
  - `inotify-tools`
  - `bc`
  - `make`

## <a name="installation-dependencies"></a>Installation dependencies

> After [**Termux:API**](https://f-droid.org/en/packages/com.termux.api/) installed, now install dependencies packages

- Install dependencies packages:<br>
  `pkg i -y termux-api imagemagick inotify-tools bc make`
