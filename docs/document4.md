# Developing with Obsidian Super Plan

*By Sathvik Kotapati & Muhammad Zaidi*

## Introduction

Obsidian Super Plan is an open source plugin that works in Obsidian and provides planning and productivity features. This plugin uses Obsidian's features to help users plan their activities, manage their time, and measure their productivity.

As you progress through this tutorial, you will learn how to improve the functionality of the Obsidian Super Plan such that it can interface with other software applications such as Google Calendar. You will learn about setting up your development environment, locating the source code, accessing the planning information and locating the user interface elements.

## Setting Up the Development Environment

> **Note:** Prior to integrating Super Plan into the third-party program, it is required to set up your local environment which allows you to make modifications to the plugin.

Install the following software before moving on:

- **Git** ~ version control system for API and code development.
- **Node.js** ~ allows developers to run Javascript locally.
- **Code editor** ~ run all code on local computer, Visual Studio Code is recommended.

Furthermore, you need to create a completely new vault inside Obsidian, through which you can try various modifications in the plugin without affecting your present planning data.

To create the proper environment, follow these steps:

1. Go to the [GitHub repository](https://github.com/Z233/obsidian-super-plan) of the Obsidian Super Plan.
2. Click on the **Code** button and get the URL for the repository.
3. Open your terminal and enter the following command:

   ```bash
   git clone https://github.com/Z233/obsidian-super-plan.git
   ```

4. Navigate into the cloned repository directory:

   ```bash
   cd obsidian-super-plan
   ```

5. Open the repository in your code editor of choice.
6. Open `package.json` in the root directory of the project.
7. In your terminal, run the following command to install the project dependencies using Yarn:

   ```bash
   yarn install
   ```

8. Review the project files and check for correct dependencies.

The repository should now be accessible locally, including the source code and configuration for the repository.

<div class="check-box">
  <strong>Verification:</strong> Ensure that you have the ability to access the source code and configuration files through your code editor as illustrated in Figure 1 below. This will assist you to determine where the integration will occur in the subsequent sections.
</div>

<p align="center">
  <img src="images/dev-environment.png" alt="Obsidian Super Plan source code and project files in the development environment" width="700">
</p>

<p align="center">
  <em>Figure 1. Obsidian Super Plan source code and project files in the development environment.</em>
</p>

## Locating Key Source and Configuration Files

The development of Super Plan for Obsidian is done by means of TypeScript and JavaScript programming languages and uses **Obsidian Plugin API** to communicate with Obsidian.

It is important to be aware of the location where scheduling data is stored to integrate Super Plan with another application such as Google Calendar.

Follow these steps to locate the source code and configuration files relevant to your integration:

1. In your code editor, open the downloaded Super Plan project.
2. Open the `src/` directory and locate the TypeScript files that parse the Markdown planning table and update activity tracking state.

   These functions can be used to extract the required scheduling data for an external application like Google Calendar.

3. Return to the root of the repository and open `manifest.json`.
4. Review the plugin's identification fields, including `name`, `id`, and `version`.
5. Open `package.json` to review existing dependencies and development scripts. You can refer to this file when adding dependencies required for your integration
6. Review the existing dependencies in `package.json` to determine whether you need additional libraries to communicate with an external application.
7. Locate the build configuration files, including `vite.config.ts` and `tsconfig.json`.

<div class="check-box">
  <strong>Check:</strong> Before you proceed, find out where in the plugin the scheduling information is stored and where you can insert code to access the external application.
</div>

<p align="center">
  <img src="images/dev-configuration.png" alt="Obsidian Super Plan configuration files showing plugin metadata and development settings" width="700">
</p>

<p align="center">
  <em>Figure 2. Obsidian Super Plan configuration files showing plugin metadata and development settings.</em>
</p>

---

[Next: Planning Data and UI Integration →](document4-part2.md)