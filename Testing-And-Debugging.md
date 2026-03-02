As discussed in [Architecture](architecture), the extension is split into a few separate parts (core extension, backing service, and UI front end). Right now this means that debugging and testing instructions vary for each section. We've covered each below, 
but in summary:

### Extension code
Anything to do with command palette integration, routing, initialization is in the core extension. Start with this before looking 
in other areas
* Code paths: https://github.com/Microsoft/vscode-mssql/extensions/mssql, the src folder excluding src/views/htmlcontent

### UI Code
Anything in the UI will likely be the Results View section
* Code paths: https://github.com/Microsoft/vscode-mssql/extensions/mssql, the src/reactviews folder
  * The grid implementation used is SlickGrid. We use a fork of a slightly old version located at https://github.com/microsoft/angular2-slickgrid.
  This may be updated in the future, but for now any pure grid-based issues can be fixed there.

### Service code
When you need to dig into complex behavior (e.g. why is there an issue in Connectivity, Intellisense, Query Execution) this
code is all in the service layer.
* Code paths: https://github.com/Microsoft/sqltoolsservice.

# Debugging
## Debugging extension-side code
Debugging our extension code is fairly straightforward: 
* Follow the [Contributing](Contributing) steps to set up the project, restore dependencies and build.
### Watch + debug (using root launch options)

1. Start watch mode from `extensions/mssql`:

```bash
yarn watch
```

2. In VS Code, open **Run and Debug** and launch **Run All Extensions**
3. Set breakpoints in `extensions/mssql/src/**` (and related webview code as needed). With the extension available, you can set breakpoints and capture events easily.
  * A good place to start is src/controllers/mainController.ts. The `activate()` function sets up all command routing so you
  can find relevant entry points to the code from there

## Debugging SQL Tools Service code
The [SQL Tools Service](https://github.com/Microsoft/sqltoolsservice) is the backing application use to handle most requests
(e.g. Connection, Intellisense, Query Execution & Results processing). For anything more than simple extension-side changes, you
may need to start testing this project. We recommend you primarily debug this by launching relevant unit tests and stepping through the code from them, since this is by far the simplest method. If it's an integration issue you might need to debug both the mssql extension and the sqltoolsservice at once - the instructions below cover this scenario, but please consider just writing a unit test for your new scenarios.

To debug, you need to
* Build your own service and copy to the extension:
  * Follow the instructions at https://github.com/Microsoft/sqltoolsservice/wiki to build the source code for the extension. 
  * Follow the instructions at https://github.com/microsoft/vscode-mssql/blob/main/DEVELOPMENT.md

* Launch the mssql extension in debug mode, then attach to the backing service
  * You should have 1 VSCode open with the vscode-mssql extension code ready for launch, and another VSCode or Visual Studio instance with the sqltoolsservice code ready to be debugged. We will first launch the extension, then attach the sqltoolsservice instance to the backing executable.
  * Go to the debug tab in VSCode and click `Launch Extension` to launch an instance of VSCode with the extension ready for use
  * Launch  and activate the extension by opening a SQL file. This will in turn launch our Microsoft.SqlTools.ServiceLayer.exe application
  * Find the PID of the process by opening Task Manager (Windows), Activity Monitor (macOS), etc. and 
  * In the other VSCode/Visual Studio instance with the sqltoolsservice code, Go to `Debug -> Attach to Process` and select the application, or for VSCode choose PID for the `Microsoft.SqlTools.ServiceLayer.exe` application
  * Set breakpoints as desired, and run VSCode scenarios. You should see your breakpoints getting hit as usual


# Testing

## Unit tests

 Install the recommended testing extensions from [`extensions.json`](https://github.com/microsoft/vscode-mssql/blob/main/.vscode/extensions.json).  Namely, you'll need:
    * `ms-vscode.extension-test-runner` for the unit tests (mostly written in Mocha)

### Unit tests + unit test debugging

From `extensions/mssql`:

```bash
yarn test
```

Debug options:
- Open the **Testing** view in VS Code.
- Use the `Unit Tests` profile discovered from `extensions/mssql/.vscode-test.mjs`.
      
     <img width="294" height="484" alt="image" src="https://github.com/user-attachments/assets/6797fe18-5c46-45f5-b93e-fa9e66b9c8a5" />
- Click **Debug Test** on a test/file/suite to run under the debugger.

## Playwright (E2E) tests
Install the recommended testing extensions from [`extensions.json`](https://github.com/microsoft/vscode-mssql/blob/main/.vscode/extensions.json).  Namely, you'll need:
    * `ms-playwright.vscode-playwright` for the Playwright E2E tests

### Playwright (E2E) tests + debugging

1. Create `extensions/mssql/test/e2e/.env` from `extensions/mssql/test/e2e/.env.example`.

1. Run E2E tests:

```bash
npx playwright test
```

Debug options:
- Open the **Testing** view in VS Code.
- Use the `Unit Tests` profile discovered from `extensions/mssql/.vscode-test.mjs`. 

<img width="304" height="384" alt="image" src="https://github.com/user-attachments/assets/e798ad7a-f98a-4c76-8db8-1194f344d637" />

- Click **Debug Test** on a test/file/suite to run under the debugger.


```bash
npx playwright test --debug
```

Or debug a single spec:

```bash
npx playwright test test/e2e/connection.spec.ts --debug
```