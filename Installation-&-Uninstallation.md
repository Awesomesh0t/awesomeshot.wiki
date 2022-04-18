> This wiki page will guide you through getting awesomeshot working on your system.<br>
>
> The first way of installing awesomeshot is by `downloading` or `cloning` the latest release.

## Table of Contents
- [Android (Termux)](#android-termux)
  - [Installation](#installation)
  - [Uninstallation](#uninstallation)

## Android (Termux)

### Installation

#### Official Repository

> **Update: :partying_face: awesomeshot is now available in the [official repos](https://github.com/termux/termux-packages/tree/master/packages/awesomeshot)**

- Installation with official repos

```bash
apt install awesomeshot
```

or

```bash
pkg i awesomeshot
```

#### Download or Clone

- Download or Clone the latest release.

```bash
git clone --depth=1 https://github.com/mayTermux/awesomeshot.git
```

- Run make install inside the script directory to install the script.

```bash
make install
```

### Uninstallation

- Run make uninstall inside the script directory to uninstall the script.

```bash
make uninstall
```