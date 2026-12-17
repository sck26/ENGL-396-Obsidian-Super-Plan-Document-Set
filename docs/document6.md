# Developer Technical Reference

*By Sathvik Kotapati & Muhammad Zaidi*

## Introduction

Obsidian Super Plan is an open-source plugin that runs within Obsidian to provide daily planning and productivity tracking. It uses the Obsidian Plugin API to build these features.

The reference manual is designed for programmers interested in contributing to the project and having knowledge of the JavaScript/TypeScript programming language, Git, and GitHub. The manual gives information on the structure of the plugin, its source files, configuration options, development commands, and data storage. Developers can use this reference manual to review the plugin's current limitations.

## Plugin Architecture Reference

The Obsidian Super Plan plugin works within the Obsidian app and uses the **Obsidian Plugin API** to access features that are already available in Obsidian. The plugin uses different components to provide users with the ability to create daily plans and track their activities. The table below explains what these components are used for.

| Component | Purpose |
| --- | --- |
| **Obsidian Plugin API** | Allows the plugin to use features from the Obsidian app |
| **TypeScript** | The main programming language used to develop Super Plan |
| **JavaScript** | Used to run the plugin within Obsidian |
| **Markdown files** | Used to save the daily plans created by the user |
| **User Interface Components** | Allow users to view their activities and see how much progress they have made |
| **Build Tools** | Help convert the source code into files that Obsidian can use |

When a user creates a daily plan, the information is saved within their Obsidian vault using Markdown files. Because of this, there is no need for an external database to store the user's daily planning information.

## Repository Structure and Source Files

The GitHub repository for Obsidian Super Plan contains the source code along with the files needed to develop and build the plugin. The table below goes over the different files and folders that developers can find in the repository and their role in development.

| File or Folder | Description |
| --- | --- |
| `src/` | Contains the main source code of the plugin |
| `scripts/` | Contains additional scripts used during development |
| `.github/workflows/` | Contains the files used to set up GitHub Actions |
| `manifest.json` | Stores basic information about the plugin |
| `package.json` | Lists the dependencies and commands used during development |
| `tsconfig.json` | Contains the settings for compiling and checking TypeScript code |
| `vite.config.ts` | Contains the settings used to build the plugin |
| `vite.config.web.ts` | Contains the settings used for the web build |
| `eslint.config.js` | Contains the rules used to check the source code |
| `yarn.lock` | Keeps track of the versions of the dependencies used in the project |
| `README.md` | Provides information on how to install and use the plugin |

<p align="center">
  <img src="images/dev-ref-repository.png" alt="Obsidian Super Plan source code and configuration files displayed on GitHub" width="550">
</p>

<p align="center">
  <em>Figure 1. Obsidian Super Plan source code and configuration files displayed on GitHub.</em>
</p>

Having an understanding of these files and folders can help developers navigate through the repository more easily. Depending on what changes a developer wants to make to the plugin, they can refer to the corresponding files listed above.

## Plugin Manifest Reference

The `manifest.json` file contains basic information about Super Plan that Obsidian uses to recognize the plugin. This includes information such as the name of the plugin, its current version, and the minimum version of Obsidian needed to run it. The table below goes over the different fields found in this file.

| Field | Value or description |
| --- | --- |
| `id` | `obsidian-super-plan` |
| `name` | Super Plan |
| `version` | `0.2.1` |
| `minAppVersion` | `0.15.0` |
| `description` | Gives a brief description of what the plugin does |
| `author` | z233 |
| `authorUrl` | Links to the GitHub profile of the developer |
| `isDesktopOnly` | Set to false, meaning the plugin is not restricted to desktop devices |

<p align="center">
  <img src="images/dev-ref-manifest.png" alt="Obsidian Super Plan manifest.json file containing plugin identification and version information" width="700">
</p>

<p align="center">
  <em>Figure 2. Obsidian Super Plan manifest.json file containing plugin identification and version information.</em>
</p>

The manifest is one of the files needed when distributing the plugin. When developers make changes to Super Plan or release a new version, they should make sure that the information within this file is up to date.

---

[Next: Local Data and Interface Reference →](document6-part2.md)