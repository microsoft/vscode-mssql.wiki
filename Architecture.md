# Eagles-eye view of the extension

![High Level Architecture](https://cloud.githubusercontent.com/assets/10819925/20546595/0f31c1c6-b0cb-11e6-94a1-e19e40f9e98e.png)

# Architecture Breakdown
There are 3 main pieces relevant to contributors
* [SQL Tools Service](https://github.com/Microsoft/sqltoolsservice). This is a common backend service that could support many different front end UIs - VSCode, Sublime, Visual Studio for Mac, or even an interactive commandline wrapper.
  * This is written in C# and runs on .Net Core. 
  * The chief benefit of this is that a large amount of existing business logic such as the SMO library can be leveraged
* [MSSQL Extension for VSCode](https://github.com/Microsoft/vscode-mssql). This is our VSCode extension, written in Typescript and integrated with most of the common [VSCode extension points](https://code.visualstudio.com/docs/extensionAPI/extension-points).
* Results View, our UI layer. This is an AngularJS web application written using Angular2, Typescript with some related libraries. 

# Communications between the app layers
| Source Layer | Target Layer | Communications Protocol  |Details  |
| ------------- |-------------| -----| -----|
| MSSQL Extension | SQL Tools Service | JSON-RPC over Std Input/Output | <ul> <li> SQL Tools Service is a child process of the extension. </li><li> Communication is over the Std I/O channel, with JSON as the communications language. </li><li>The [language server protocol](https://github.com/Microsoft/language-server-protocol) used by many other extensions is the basis for this pattern. It allows us to standardize on a common protocol that is being supported in many IDEs and editors. One key difference is that we add new message types not needed by regular language servers, for example to connect and execute queries </li></ul> |
| MSSQL Extension | Results View (WebView component) | Standard Client/Server HTTP protocol | <ul><li>The extension acts as the server for the front-end Results View client.</li><li>Web Sockets are used to support more interactive updates and protocols.</li></ul> |

# Example flow diagram
For reference, here is the execution flow for a T-SQL query. It covers basic message passing and gives an idea of the basic app layers.

![Query Execution Flow Diagram](https://cloud.githubusercontent.com/assets/10819925/20547124/e4372f34-b0ce-11e6-948b-79d44ee53253.png)