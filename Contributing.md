# Contributor Guide
The instructions below will help you set up your development environment to contribute to this repository.
Make sure you've already cloned the repo.  :smile:

## Ways to Contribute
Interested in contributing to the mssql project? There are plenty of ways to contribute, all of which help make the project better.
* Submit a [bug report](https://github.com/Microsoft/vscode-mssql/issues/new) or [feature suggestion](https://github.com/Microsoft/vscode-mssql/issues/new) through the Issue Tracker
* Review the [source code changes](https://github.com/Microsoft/vscode-mssql/pulls)
* Submit a code fix for a bug (see `Submitting Pull Requests` below)
* Participate in [discussions](https://github.com/Microsoft/vscode-mssql/issues) or [gitter](https://gitter.im/Microsoft/mssql)

## Getting Started

### Installing Dependencies

1. [Install Node.js](https://nodejs.org/en/download/package-manager/)

From a shell, ensure at least:
* node >= 24
* npm >= 11

```bash
$ node -v && npm -v
v24.16.0
11.13.0
```

### Building and Running

1. Install all the build dependencies:

```bash
# From the repository root:
npm install
```

2. Compiling the code

```bash
# From the repository root:
npm run build # build all extensions
npm run build -- --target mssql # build only the MSSQL extension

npm run watch # "watch" mode where it will continually recompile whenever changes are detected
```

3. Launch the extension in a new VS Code window

From the "Run and Debug" view in VS Code, run the "Launch All Extensions" target.

### Debugging

Most of the extension code can be debugged directly by setting breakpoints in VS Code.  The React-based features, however, are run in isolated webviews, and must be debugged by using the Developer Tools (`Help` -> `Toggle Developer Tools`) of the `Extension Host` window from the "Launch Extension" target.  Additional information on developing these React-based features can be found [here](https://github.com/microsoft/vscode-mssql/blob/main/src/reactviews/README.md).

### Testing

Tests should be run with changes.  Before you run tests, make sure you have built the extension.

```bash
# From the repository root:
npm run test # run unit tests for all extensions
npm run test -- --target mssql # run unit tests only for the MSSQL extension
```
To run the tests within Visual Studio Code, change the debug profile to "Launch Tests" and press `F5`.

## Packaging

### Install the Visual Studio Code Extension Manager (VSCE)
Before packaging via gulp, ensure that you have the "vsce" tool installed globally.  Otherwise, the package step will fail. This is not needed if you are just building and/or running tests.

```bash
# From the repository root:
npm install --global vsce
```

The `package` command will package the extension into a .vsix file, which can be installed in any VS Code installation by dragging it into the "Extensions" view.  It will also transpile the TypeScript into the `out\src` and `out\test` folders.

```bash
# From the repository root:
npm run package # bundle all extensions into .vsix files; "online" vsix for the MSSQL extension
npm run package -- --target mssql # bundle only the MSSQL extension

# Note: MSSQL can either download the necessary .NET files at first launch ("online"), or those files can be packaged into the VSIX ("offline").  "Online" mode is default unless otherwise specified:

npm run package -- --target mssql --offline
```

* **Offline bundles** are VSIX packages which includes all the service dependencies bundled in for offline installation.
* **Online bundles** do not include these service dependencies; instead, they will be downloaded when the extension is first launched.

## Localization

[Localization information here](https://github.com/microsoft/vscode-mssql/blob/main/localization/README.md)

## Contribution License Agreement
In order to contribute, you will need to sign a [Contributor License Agreement](https://cla.microsoft.com/).  All you need to do is to submit a pull request, then the PR will get appropriately labeled (e.g. `cla-required`, `cla-norequired`, `cla-signed`, `cla-already-signed`). If you already signed the agreement we will continue with reviewing the PR, otherwise system will tell you how you can sign the CLA. Once you sign the CLA all future PR's will be labeled as `cla-signed`.

## Code of Conduct
This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Submitting Pull Requests
We welcome pull requests!  Fork this repo and send us your contributions.  Go [here](https://help.github.com/articles/using-pull-requests/) to get familiar with GitHub pull requests.

Before submitting your request, ensure that both `yarn gulp build` and `yarn gulp test` succeed.
