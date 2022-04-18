This page lists the program/dependencies Awesomeshot needs to run.

## Table of Contents

- [Required dependencies](#required-dependencies)
- [Installation dependencies](#installation-dependencies)
- [Optional dependencies](#optional-dependencies)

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

## <a name="optional-dependencies"></a>Optional dependencies

[Screen Master](https://play.google.com/store/apps/details?id=pro.capture.screenshot) is powerful screenshot app, with various image annotation methods. You can also drag selection screenshot output

> **NOTE**: if you use this, you must set the value variable `screenshot_result_path` on your config to `/sdcard/Pictures/ScreenMaster`

|Screen Master|Preview|
|--|--|
|![screenmaster1](https://user-images.githubusercontent.com/66439853/163759470-8872ea98-ecf0-4e2f-9cb0-2c414ecf2b63.png)|![screenmaster2](https://user-images.githubusercontent.com/66439853/163759475-a8d85429-45a2-42e9-b39d-b9ec01137e37.png)|

