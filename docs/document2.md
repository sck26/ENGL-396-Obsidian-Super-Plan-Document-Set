# Obsidian Super Plan: Core Features and Functionality for Developers

## Introduction

Despite the fact that almost all users operate with Super Plan using its graphs and timers, the developers and the contributors of the open source community have to understand how this plugin functions internally. The following description of the internal architecture of the plugin intended for developers and advanced users of Obsidian is based on certain understanding of JavaScript, TypeScript and GitHub. This description is aimed at showing the architecture of the plugin, the work of its data processing, its interaction with API and the tools necessary for manipulation with the source code.

## Plugin Architecture and the Obsidian API

Obsidian Super Plan is free and operates within the primary desktop application of Obsidian. It should be noted that since Electron (platform allowing to build desktop applications based on the web) is being used for the development of the Obsidian application and its extensions, including "Super Plan," the apps are written in the TypeScript programming language and then compiled into common JavaScript.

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

In addition, the metadata and plugin configuration are kept in the JSON files present in the hidden folder called `.obsidian/plugins/`. `Data.json` is the file in which the custom configuration of the user is stored, like the path where daily planning files need to be stored or the desired date format. In addition to that, `manifest.json` file contains the minimal configuration of the plugin that is needed for loading the plugin by Obsidian.

## User Interface Components and the DOM

The UI is constructed at the front-end using Super Plan HTML and CSS to Obsidian’s **Document Object Model (DOM)**. DOM refers to the graphical representation of application windows which allows JavaScript to manipulate the contents within the windows dynamically without having to reload the whole application.

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.05.54 PM.png" alt="Obsidian Super Plan custom UI components and configuration view" width="700">
</p>

<p align="center">
  <em>Figure 4. Obsidian Super Plan custom UI components and configuration view. Obsidian Super Plan, Version 0.2.1 (2023).</em>
</p>

With the DOM being combined with the Obsidian API, the plugin provides the following combination of user interfaces:

- First, there is the **parser of the planning table** that uses the Markdown editor view in order to change statuses of tasks directly in the note.
- Second, there is the **status bar item** that relies on the native Obsidian API function in order to create an activity indicator that appears in the bottom part of the application window.
- Finally, there is the **mini-tracker window** that creates a separate HTML window with `styles.css` in order to have the timer visible when switching notes.

## Development Environment

Since the Obsidian project is able to run compiled JavaScript, and it has no idea about the actual file written by the TypeScript authors, there should be some specific tools for contributing to the Super Plan project repository:

- **Git and GitHub:** For the purpose of cloning the source code and implementing version control, along with downloading the files of the final release (`main.js`, `manifest.json` and `styles.css`).
- **Node.js and npm:** Required in the development environment for the installation of external packages and libraries, mostly the obsidian TypeScript definitions library which assists developers in getting auto-complete and verifying the code against the API.
- **TypeScript and Code Bundler:** Developers have to use TypeScript files and some code editor (Visual Studio Code, for example), and then bundle everything in a single `main.js` file that will be run by Obsidian.

There are still some limitations that should be taken into account when developing a software solution.

The lack of the REST API or webhooks in Super Plan means that any other app, such as Google Calendar, will not be able to integrate with this plugin using the programming code.

Also since the plugin is completely dependent on the main window of Obsidian, it will not be able to run any timers and provide the user with desktop notifications in case the application has been closed by the user.

Due to the fact that the mini-tracker window works on the basis of desktop windows, it will not work in the mobile version of Obsidian.