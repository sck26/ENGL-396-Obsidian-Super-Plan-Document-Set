# Local Data and Interface Reference

*By Sathvik Kotapati & Muhammad Zaidi*

## Local Data and Configuration Reference

Super Plan makes use of the user's existing Obsidian vault to store daily planning information. The daily plans are saved as Markdown files, while the settings of the plugin can be saved in a JSON file. The table below goes over the different files and folders used to store this information.

| File/Folder | Purpose |
| --- | --- |
| `Daily Plans/` | An example of a folder where users can store their daily plans. |
| `YYYY-MM-DD.md` | How daily planning files can be named, which can be customized in settings. |
| `.obsidian/plugins/obsidian-super-plan/` | The folder where the plugin files are installed |
| `main.js` | The JavaScript file used to run the plugin |
| `manifest.json` | Contains information that helps Obsidian identify the plugin |
| `styles.css` | Controls the appearance of the plugin's interface |
| `data.json` | Stores the settings saved by the user |

For example, if a user creates a daily plan for November 13, 2026, the file could be saved as `2026-11-13.md` within the Daily Plans folder. The location and name of the file depend on the settings chosen by the user.

<p align="center">
  <img src="images/dev-ref-planning-data.png" alt="Obsidian Super Plan daily planning information" width="700">
</p>

<p align="center">
  <img src="images/dev-ref-plugin-settings.png" alt="Obsidian Super Plan plugin configuration settings" width="450">
</p>

<p align="center">
  <em>Figure 3. Obsidian Super Plan daily planning information and plugin configuration settings.</em>
</p>

Developers who want to make changes to how Super Plan stores or retrieves information should be familiar with these files and how they are organized within the user's vault.

## User Interface Components Reference

The main way users interact with Super Plan is through the planning table, where they can create and make changes to their daily plans. The plugin also has other features that allow users to keep track of their activities without having to constantly look at the planning table.

| Component | Description |
| --- | --- |
| **Planning Table** | Allows users to add, edit, and view their planned activities along with their calculated values |
| **Plan Tracker** | Shows information about the current activity on the Obsidian status bar |
| **Mini-Tracker Window** | Allows users to view the progress of their activities through a separate floating window |
| **Plugin Settings** | Allows users to change their planning folder, date format, and activity tracking preferences |

<p align="center">
  <img src="images/dev-ref-interface.png" alt="Obsidian Super Plan planning table and Mini-Tracker user interface components" width="700">
</p>

<p align="center">
  <em>Figure 4. Obsidian Super Plan planning table and Mini-Tracker user interface components.</em>
</p>

Each of these components serves a different purpose for the user. When making changes to the interface, developers should also consider how these changes could affect the other components of the plugin.

---

[← Previous: Architecture and Repository Reference](document6.md)

[Next: Development Commands and Limitations →](document6-part3.md)