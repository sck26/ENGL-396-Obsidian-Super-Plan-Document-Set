# Features and Settings Reference

*By Sathvik Kotapati & Muhammad Zaidi*

## Introduction

Obsidian Super Plan is a free and open-source plugin which manages your day and tracks productivity through a planning table and mini tracker.

This reference guide allows users to troubleshoot or navigate its available features, settings, planning table columns, and keyboard shortcuts. This document covers common issues you may encounter while using the plugin. It does not cover every possible issue; refer to the [FAQ page](document7.md) for further assistance.

## Planning Table Reference

The planning table is one of the trademark components of Obsidian Super Plan. It displays scheduled durations of activities and their planned order within a user’s day. The table also contains several ambiguous named columns that users may not understand when editing their schedule.

| Symbol | Definition |
| --- | --- |
| **#** | Displays the chronological order of events, from earliest to furthest away |
| **F** | Represents whether or not an event is in a fixed timeslot. If not it means it can be moved |
| **Start** | When an activity starts, default is UTC ( can be customized in settings ) |
| **Activity** | Name or description given to an activity |
| **Length** | Length of activity in minutes |
| **R** | Contains an additional activity-related checkbox used by the planning interface. |
| **ActLen** | A duration value calculated automatically by the plugin based on the planning table. |

> **Important:** Do not modify the **ActLen** column—Super Plan calculates its value automatically.

The table also consists of the total time column that is used to display the information related to the planned day.

A new table includes a starting row and an **END** row. Do not remove the **END** entry. The user is allowed to perform activities within these rows.

<p align="center">
  <img src="images/ref-planning-table.png" alt="Obsidian Super Plan planning table showing activity columns and scheduled information" width="700">
</p>

<p align="center">
  <em>Figure 1. Obsidian Super Plan planning table showing activity columns and scheduled information.</em>
</p>

## Keyboard Shortcuts Reference

Obsidian Super Plan provides many keyboard shortcuts to help users navigate efficiently between cells and manage activities. Here are the most common ones:

| Shortcut | Function |
| --- | --- |
| `Tab` | Shifts cursor to the adjacent cell in the planning table |
| `Shift + Tab` | Moves to the left adjacent cell in the planning table |
| `Enter` | Moves cursor to next cell and adds a row if cursor was previously on the right most column. |
| `Alt + B` | Marks the activity as done or starts the activity |
| `Command + P` | Opens the Obsidian Command Palette on Mac. |
| `Ctrl + P` | Opens the Obsidian Command Palette on Windows. |

The **Command Palette** is an Obsidian search menu that lets you run commands for installed plugins.

## Plugin Settings Reference

Super Plan provides several settings to control how daily planning notes are identified and tracking information is displayed. These options are in the Super Plan section of Settings:

| Setting | Description |
| --- | --- |
| **Daily Plan Note Folder** | Specifies the folder that has daily planning notes. |
| **Daily Plan Note Format** | Defines the naming format for identifying daily planning notes. |
| **Enable Activity Name Auto-Completion** | Enables activity name suggestions when the required modified Dataview plugin is installed. |
| **Progress Type** | Controls the type of activity progress indicator displayed in the status bar. |
| **Enable Notification** | Enables notifications related to the current activity. |
| **Minutes Left To Send Notice** | Specifies how many minutes before an activity ends a notification should be displayed. |
| **Enable Mini Tracker** | Enables the mini window showing live current activity |

For example, the user can decide that the name of the daily note folder will be "Daily Plans," and the format of the note be "YYYY-MM-DD." Thus, using these two pieces of information, Super Plan would be able to recognize notes with names like "2026-11-13."

<p align="center">
  <img src="images/ref-plugin-settings.png" alt="Obsidian Super Plan settings for daily planning and activity tracking" width="650">
</p>

<p align="center">
  <em>Figure 2. Obsidian Super Plan settings for daily planning and activity tracking.</em>
</p>

---

[Next: Tracking and Troubleshooting Reference →](document5-part2.md)