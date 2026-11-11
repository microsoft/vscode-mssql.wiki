# Roadmap

## Table of Contents

- [Overview](#overview)
- [Feature Roadmap](#feature-roadmap)
  - [2024](#2024)
  - [2025](#2025)
  - [2026](#2026)
  - [Future Initiatives](#future-initiatives)
- [Looking for Other Features?](#looking-for-other-features)
- [Contribute](#contribute)

---

## Overview

The [**MSSQL Extension for Visual Studio Code**](aka.ms/vscode-mssql) is designed to empower developers by providing a seamless and modern database development experience. Our goal is to make SQL development more productive and intuitive by integrating essential features such as schema management, query execution, and AI-powered assistance.

> [!NOTE]  
> While our primary focus is on developers, we recognize that database work often encompasses more than just development tasks. The extension delivers a developer-first experience, empowering developers to work seamlessly with databases while supporting essential workflows for modern application development.

Our strategy revolves around three key areas:

1. **Developer productivity** – Streamlining workflows, improving UI/UX, and reducing friction in database interactions.
1. **Seamless development from local to cloud** – Enabling developers to start locally in VS Code using local database containers or Dev Containers while ensuring a smooth transition to cloud environments with CI/CD support and cloud-native deployments.
1. **Schema Management & API-Driven Development** – Expanding schema design capabilities and enabling modern API-driven workflows to make database access seamless for application developers.

## Feature roadmap

The MSSQL extension roadmap provides visibility into our plans. Unlike a blank slate approach, this roadmap builds upon our previous work and direct feedback from developers across multiple platforms, including GitHub issues, Stack Overflow discussions, LinkedIn, Twitter, and face-to-face engagements.

We encourage developers to **[contribute ideas](https://github.com/microsoft/vscode-mssql/discussions), [report bugs](https://aka.ms/vscode-mssql-bug), and [suggest new features](https://aka.ms/vscode-mssql-feature-request)** to shape the future of the extension.

> [!NOTE]  
> We continuously adjust priorities based on community feedback, technical feasibility, and developer needs.

### Values

- Prioritize quality, performance, and ease of use to help developers stay productive.  

- Enable smooth transitions between local and cloud-based SQL development environments.  

- Actively listen to developer feedback and continuously evolve the extension based on real-world use cases.

### Annotations

The following annotations provide insight into the status of each feature in our roadmap.

| Symbol | Status | Description |
|--------|--------|-------------|
| ⬜ | Work Not Started | The feature is planned but has not yet been worked on. |
| 🏃 | Ongoing Work | The feature is actively being developed and will be released soon. |
| ✅ | Work Completed | The feature has been fully implemented and is available. |
| 💪 | Stretch Goal | A feature we aim to deliver, but its timeline depends on priorities and resources. |
| 🔴 | Missing Link | A dependency or blocker preventing progress on a feature. |  

We update these statuses regularly to reflect the latest progress on the MSSQL extension for VS Code.

---

<details open>
<summary>

## 2024

</summary>

### **[Release milestone: November 2024 – v1.26](https://github.com/microsoft/vscode-mssql/milestone/41)**

#### UI Enhancements

- ✅ Connection Dialog – Public Preview
- ✅ Object Explorer Filters – Public Preview
- ✅ Query Results – Public Preview
- ✅ Execution Plan Visualizer – Public Preview
- ✅ Table Designer (v1) – Public Preview

---

### **[Release milestone: December 18, 2024 – v1.27](https://github.com/microsoft/vscode-mssql/milestone/42)**

#### Core

- ✅ Connection Dialog, Table Designer, and Query Results Pane improvements

---

</details>

<details open>
<summary>

## 2025

</summary>

### **[Release milestone: January 29, 2025 – v1.28](https://github.com/microsoft/vscode-mssql/milestone/43)**

#### Core

- ✅ SQL Language Variant Detection
- ✅ Connection Dialog, Table Designer, and Query Results Pane improvements

---

### **[Release milestone: February 26, 2025 – v1.29](https://github.com/microsoft/vscode-mssql/milestone/44)**

#### Core

- ✅ Getting Started Walkthroughs
- ✅ Miscellaneous bug fixes and improvements

---

### **[Release milestone: March 31, 2025 – v1.30](https://github.com/microsoft/vscode-mssql/milestone/45)**

#### Core

- ✅ Bug Fixes / Enhancements

#### Schema Management

- ✅ Schema Compare – Private Preview

---

### **[Release milestone: April 30, 2025 – v1.31](https://github.com/microsoft/vscode-mssql/milestone/47)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ GitHub Copilot - Private Preview

#### Schema Management

- ✅ Schema Designer – Private Preview
- ✅ Schema Compare – Public Preview

---

### **[Release milestone: May 19, 2025 – v1.32](https://github.com/microsoft/vscode-mssql/milestone/48)**

#### UI Enhancements 

- ✅ Connection Dialog – GA
- ✅ Object Explorer Filters – GA
- ✅ Query Results – GA
- ✅ Execution Plan Visualizer – GA
- ✅ Table Designer (v1) – GA

#### Schema Management

- ✅ Schema Designer – Public Preview

#### GitHub Copilot

- ✅ Chat integration - Public Preview

---

### **[Release milestone: June 18, 2025 – v1.33](https://github.com/microsoft/vscode-mssql/milestone/49)**

#### Core

- ✅ Bug Fixes / Enhancements

#### Connectivity  

- ✅ Connection Groups

#### Schema Management

- ✅ Schema Designer - Bug fixes - Public Preview
- ✅ Schema Compare - Bug fixes - Public Preview

#### GitHub Copilot

- ✅ Agent tools

#### Deployments

- ✅ Local SQL Server Container – Public Preview

---

### **[Release milestone: July 23, 2025 – v1.34](https://github.com/microsoft/vscode-mssql/milestone/50)**

#### Core

- ✅ Bug Fixes / Enhancements

#### Connectivity  

- ✅ Color-code connections

#### GitHub Copilot

- ✅ Agent Tools Enhancements

---

### **[Release milestone: August 13, 2025 – v1.35](https://github.com/microsoft/vscode-mssql/milestone/51)**

#### Core

- ✅ Bug Fixes / Enhancements

#### Schema Management

- ✅ Schema Compare – GA
- ✅ Schema Designer – GA

#### Deployments

- ✅ Local SQL Server Container – GA

---

### **[Release milestone: September 11, 2025 – v1.36](https://github.com/microsoft/vscode-mssql/milestone/52)**

#### Core

- ✅ Bug Fixes / Enhancements

#### Fabric integration

- ✅ Connectivity (Browse) - Public Preview
- ✅ SQL database in Fabric provisioning - Public Preview

#### GitHub Copilot

- ✅ Slash commands

---

### **No release for October, 2025**

---

### **[Release milestone: November 18, 2025 – v1.37](https://github.com/microsoft/vscode-mssql/milestone/55)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ AzureGov support
- ✅ Change log (In-product announcements)
- ✅ Edit data - Preview (`Experimental feature`)

#### GitHub Copilot

- ✅ Chat integration - GA

#### Schema Management

- ✅ DACPAC import/export - Preview (`Experimental feature`)
- ✅ SQL Database Projects publish dialog - Preview (`Experimental feature`)

---

### **[Release milestone: December 16, 2025 – v1.38](https://github.com/microsoft/vscode-mssql/milestone/56)**

#### Core

- ✅ Bug Fixes / Enhancements

---

</details>

<details open>
<summary>

## 2026

</summary>

### **[Release milestone: January 28, 2026 – v1.39](https://github.com/microsoft/vscode-mssql/milestone/57)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ ADS Migration toolkit (Connections, connection groups)
- ✅ Edit data - Public Preview

#### Schema Management
- ✅ SQL Database Projects publish dialog - Public Preview
- ✅ DACPAC import/export - Public Preview

---

### **[Release milestone: February 25, 2026 – v1.40](https://github.com/microsoft/vscode-mssql/milestone/58)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ ADS Migration toolkit (Settings, key bindings)
- ✅ Backup / Restore database - Public Preview
- ✅ Basic Database Management Dialog (New, rename, drop) - Public Preview
- ✅ Query Profiler - Public Preview

#### Schema Management

- ✅ SQL Database Projects publish dialog - GA
- ✅ Database Object Search (+ scripting options) - Public Preview
- ✅ Flat File Import - Public Preview

---

### **[Release milestone: March 18, 2026 – v1.41](https://github.com/microsoft/vscode-mssql/milestone/59)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ SQL Database projects - Code analysis - GA
- ✅ SQL Notebooks - Public Preview
- ✅ Edit data - GA

#### Schema Management

- ✅ DACPAC import/export - GA
- ✅ Data API Designer - Public Preview

#### GitHub Copilot

- ✅ Schema Designer integration - Public Preview
- ✅ Data API builder integration - Public Preview

#### Fabric integration

- ✅ Connectivity (Browse) - GA
- ✅ SQL database in Fabric provisioning - GA

---

### **[Release milestone: April 22, 2026 – v1.42](https://github.com/microsoft/vscode-mssql/milestone/60)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ Backup / Restore database - GA
- ✅ Basic Database Management Dialog (New, rename, drop) - GA
- ✅ Query Profiler - GA

#### Schema Management

- ✅ Database Object Search (+ scripting options) - GA
- ✅ Flat File Import - GA

---


### **[Release milestone: June 02, 2026 – v1.44](https://github.com/microsoft/vscode-mssql/milestone/62)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ SQL Notebooks - GA

#### Azure integration

- ✅ Azure SQL Database provisioning - Public Preview 

GitHub Copilot

- ✅ Schema Designer integration - GA
- ✅ Data API builder integration - GA

---

### **[Release milestone: July 15, 2026 – v1.44](https://github.com/microsoft/vscode-mssql/milestone/63)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ New Results Grid Experience - Public Preview

#### Settings

- ✅ Shortcuts Configuration - Public Preview 

---

### **[Release milestone: August 19, 2026 – v1.45](https://github.com/microsoft/vscode-mssql/milestone/66)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ New Results Grid experience - GA
- ✅ MSSQL extension support in Open VSX (Cursor, VSCodium, Windsurf, etc.)

#### Settings

- ✅ Shortcuts Configuration - GA 
- ✅ New SQL Formatter - Public Preview 

#### Azure integration

- ✅ Azure SQL Database provisioning - GA

---

### **[Release milestone: September 29, 2026 – v1.46](https://github.com/microsoft/vscode-mssql/milestone/67)**

#### Core

- ⬜ Bug Fixes / Enhancements
- ✅ Landing page and guided Getting Started flow - Public Preview

#### Settings

- ✅ New SQL Formatter - GA 

---

### **[Release milestone: October 21, 2026 – v1.47](https://github.com/microsoft/vscode-mssql/milestone/68)**

#### Core

- ✅ Bug Fixes / Enhancements
- ✅ Landing page and guided Getting Started flow - GA

---

### **[Release milestone: November 17, 2026 – v1.48](https://github.com/microsoft/vscode-mssql/milestone/71)**

#### Core

- ⬜ Bug Fixes / Enhancements
- 🏃 Query Performance dashboard with GitHub Copilot — Preview 
- 🏃 Multi-Query Results grid — Preview 
- 🏃 Live query plan — Preview 

#### Application 

- 🏃 Data API (DAB) Cloud Deployment skills for the Microsoft SQL VS Code Agent Plugin

#### Azure integration

- 🏃 Azure SQL database container provisioning - Preview
- 🏃 Local to Cloud Deployment wizard - Preview

---

### **[Release milestone: December 16, 2026 – v1.49](https://github.com/microsoft/vscode-mssql/milestone/74)**

#### Core

- ⬜ Bug Fixes / Enhancements
- ⬜ Live query plan — GA

#### Azure integration

- ⬜ Azure SQL database Hyperscale provisioning - Preview
- ⬜ Azure SQL database container provisioning - GA

#### GitHub Copilot

- ⬜ Inline Code Completion - Preview

---
### **[Release milestone: January 20, 2026 – v1.50](https://github.com/microsoft/vscode-mssql/milestone)**

#### Core

- ⬜ Bug Fixes / Enhancements
- ⬜ Query Performance dashboard with GitHub Copilot — GA
- ⬜ Multi-query results grid — GA

#### Azure integration

- ⬜ Azure SQL database Hyperscale provisioning - Preview
- ⬜ Local to Cloud Deployment wizard - Preview - GA

---

</details>

<details open>
<summary>

## Future Initiatives

</summary>

These features are planned for future releases but don't have specific timelines yet. Priorities may shift based on community feedback and technical feasibility.

#### GitHub Copilot & AI
- ⬜ Database creation and deployment agent tools
- ⬜ Query Results integration

#### Developer Tools
- ⬜ Azure SQL bindings for Functions
- ⬜ Fabric User data functions
- ⬜ Rayfin/Fabric Apps integration
- ⬜ RAG Application QuickStart
- ⬜ Built-in ALM tools (SQL project-based source control & environment promotion)

</details>

---

## Looking for Other Features?  

We understand that some users may be looking for features like: SQL Agent. These features are **not currently planned** for the MSSQL extension. 

However, we would love to hear your ideas! Visit the [Contribute](#contribute) section to share your feedback and help shape the future of the extension. 

---

## Contribute

We actively encourage **developers and the community** to help shape the future of the MSSQL extension by sharing feedback, reporting bugs, and suggesting new features. Your contributions drive improvements, and we welcome your input through the following channels:

- **[Contribute ideas](https://github.com/microsoft/vscode-mssql/discussions)** – Share feedback and discuss potential improvements.  

- **[Report bugs](https://aka.ms/vscode-mssql-bug)** – Help us identify and fix issues.  

- **[Suggest new features](https://aka.ms/vscode-mssql-feature-request)** – Propose enhancements and new capabilities.  

**Join the discussion through**:

  - [GitHub discussions](https://github.com/microsoft/vscode-mssql/discussions) – Engage with the community and share ideas.
  
  - [Stack Overflow](https://stackoverflow.com/questions/tagged/visual-studio-code) – Ask and answer community questions.
  
  - [LinkedIn](https://www.linkedin.com/showcase/vs-code) – Follow updates and engage in conversations.
  
  - [Twitter/X](https://x.com/AzureSQL) – Get the latest news and feature announcements.

For an overview of our **ongoing and upcoming work**, refer to the **[Feature Roadmap](#feature-roadmap)** section.

Your feedback is invaluable in ensuring the extension continues to evolve in a way that benefits developers. 🚀