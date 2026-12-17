# User Interface and Development Environment

*By Sathvik Kotapati & Muhammad Zaidi*

## User Interface Components and the DOM

The UI is constructed at the front-end using Super Plan HTML and CSS to Obsidian’s **Document Object Model (DOM)**. DOM refers to the graphical representation of application windows which allows JavaScript to manipulate the contents within the windows dynamically without having to reload the whole application.

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.05.54 PM.png" alt="Obsidian Super Plan manifest.json file on GitHub" width="700">
</p>

<p align="center">
  <em>Figure 4. Obsidian Super Plan manifest.json file on GitHub. Obsidian Super Plan, Version 0.2.1 (2023).</em>
</p>

With the DOM being combined with the Obsidian API, the plugin provides the following combination of user interfaces:

- **Planning table parser:** Uses the Markdown editor view to update task statuses directly in the note.
- **Status bar item:** Uses the Obsidian API to display an activity indicator at the bottom of the application window.
- **Mini-Tracker window:** Renders a separate HTML window styled with `styles.css` so the timer stays visible while switching notes.

## Development Environment, Tools, and Limitations

Since the Obsidian project is able to run compiled JavaScript, and it has no idea about the actual file written by the TypeScript authors, there should be some specific tools for contributing to the Super Plan project repository:

- **Git and GitHub:** Used to clone the repository, manage version control, and download release files (`main.js`, `manifest.json`, and `styles.css`).
- **Node.js and npm:** Required in the development environment for the installation of external packages and libraries, mostly the obsidian TypeScript definitions library which assists developers in getting auto-complete and verifying the code against the API.
- **TypeScript and Code Bundler:** Edit the TypeScript source files in a code editor (such as Visual Studio Code) and bundle them into a single `main.js` file for Obsidian to run.

There are still some limitations that should be taken into account when developing a software solution.

Firstly, the lack of the REST API or webhooks in Super Plan means that any other app, such as Google Calendar, will not be able to integrate with this plugin using the programming code.

Secondly, as the plugin is completely dependent on the main window of Obsidian, it will not be able to run any timers and provide the user with desktop notifications in case the application has been closed by the user.

Finally, due to the fact that the mini-tracker window works on the basis of desktop windows, it will not work in the mobile version of Obsidian.

---

[← Previous: Technical Architecture for Developers](document2.md)