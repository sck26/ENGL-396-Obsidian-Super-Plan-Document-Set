# Technical Architecture for Developers

*By Sathvik Kotapati & Muhammad Zaidi*

## Introduction

While most users interact with Super Plan through its tables and timers, developers and open-source contributors need to understand how the plugin works internally. The following description of the internal architecture of the plugin intended for developers and advanced users of Obsidian is based on certain understanding of JavaScript, TypeScript and GitHub. This description is aimed at showing the architecture of the plugin, the work of its data processing, its interaction with API and the tools necessary for manipulation with the source code.

## Plugin Architecture and the Obsidian API

Obsidian Super Plan is free and operates within the primary desktop application of Obsidian. Because Obsidian and its plugins (including Super Plan) run on Electron—a framework for building desktop apps with web technologies—Super Plan is written in TypeScript and compiled into JavaScript.

The Plugin does not require remote servers and runs locally, interacting with the primary Obsidian application by means of **Obsidian Plugin API**. Obsidian Plugin API is the set of functions that provide interaction between various software products through Obsidian. To work with the open file and monitor the user actions, Super Plan utilizes Obsidian Plugin API.

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.05.22 PM.png" alt="Obsidian Super Plan repository structure and source files" width="700">
</p>

<p align="center">
  <em>Figure 3. Obsidian Super Plan repository structure and source files. Obsidian Super Plan, Version 0.2.1 (2023).</em>
</p>

## Backend Data Storage and File Formats

The key aspect of the backend of the application that a developer should know about concerns its handling of data. In general, most online productivity tools usually store their user data in external SQL databases or in cloud-based storage. However, Super Plan utilizes local storage of plain text located in the directory called **Obsidian Vault** of each user.

First, all the scheduling data of each user is stored in regular Markdown files (`.md`). Thus, after users generate their planning tables, they will not be stored in the database. Instead, the plugin code will parse the task titles, allocated time periods, and statuses from Markdown table rows and columns, converting them into JavaScript objects in the process of work.

Metadata and plugin settings are stored in JSON files inside the hidden `.obsidian/plugins/` folder. The `data.json` file stores user preferences (such as the daily planning folder path and date format), while `manifest.json` contains the core metadata Obsidian needs to load the plugin.

---

[Next: User Interface and Development Environment →](document2-part2.md)