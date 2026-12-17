# Planning Data and UI Integration

*By Sathvik Kotapati & Muhammad Zaidi*

## Inspecting Local Planning Data and Settings

Before integrating Super Plan into the external program, you should know where the planning information from Super Plan is located. In particular, the daily plan is saved in the Obsidian vault as a Markdown file by the plugin. You can use the information to get the activity name, time when it started, and its duration.

Follow these steps to locate and examine the planning data needed for your development:

1. Install Obsidian and select the vault where you would like to add the Super Plan plugin.
2. Make a note which would be used in the future while creating plans for actions that occur daily.
3. Open the **Command Palette** and select **Insert new plan**.
4. Create a sample task with parameters including name, start time, and time needed.
5. Open the corresponding Markdown file in your code editor.
6. Identify how the activity name/time and duration are stored, as shown in Figure 3.
7. Navigate to `.obsidian/plugins/obsidian-super-plan` in your vault.
8. Open `data.json` to view the settings that control where your planning notes are stored.

The information collected from the planning that is in Markdown files can be used for creating events through an external application such as Google Calendar. The configuration settings available in `data.json` will be helpful in identifying the location of the planning files.

<p align="center">
  <img src="images/dev-planning-data.png" alt="Obsidian Super Plan local planning data and plugin configuration files" width="700">
</p>

<p align="center">
  <em>Figure 3. Obsidian Super Plan local planning data and plugin configuration files.</em>
</p>

<div class="check-box">
  <strong>Verification:</strong> Verify that you have access to the activity name, start time of the activity, and duration needed for your integration.
</div>

> **Note:** Before any further development or modification of data, make sure you have a backup of your original data.

## Identifying UI Entry Points for Your Integration

While integrating Super Plan with another application, it is necessary to identify the place where it would be better to add some functionality into the existing interface. There are three main interfaces in Super Plan, including: **Planning Table**, **Plan Tracker**, and **Mini Tracker**. Their analysis will allow identifying the optimal place for providing interaction with an external application.

To examine the interface components, follow these steps:

1. Start using Obsidian and open the document with daily planning notes.
2. Identify the planning table and understand what information from the table can be transferred to another program by analyzing its columns.
3. Edit an activity's name or duration to observe how the interface updates.
4. Locate **Plan Tracker** in the status bar at the bottom of Obsidian.
5. Access the settings of the Super Plan plugin.
6. Toggle on **Enable Mini Tracker** in the settings.
7. Return to your daily planning note and locate the **Mini-Tracker** window (Figure 4).
8. Examine the three main elements of the interface and identify where you can integrate your control.

<div class="check-box">
  <strong>Check:</strong> The plugin should now display the planning interface and available tracking components.
</div>

<p align="center">
  <img src="images/dev-interface-components.png" alt="Obsidian Super Plan user interface components displaying planning and tracking information" width="700">
</p>

<p align="center">
  <em>Figure 4. Obsidian Super Plan user interface components displaying planning and tracking information.</em>
</p>

For instance, while trying to achieve an integration between Super Plan and Google Calendar, then one can add the export button in the planning table so that it becomes easy for the users to transfer their scheduling to Google Calendar.

<div class="check-box">
  <strong>Check:</strong> Identify which interface component you want to modify and how users would interact with your integration.
</div>

---

[← Previous: Development Environment and Source Code](document4.md)

[Next: Building and Testing the Plugin →](document4-part3.md)