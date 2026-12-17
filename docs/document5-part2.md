# Tracking and Troubleshooting Reference

*By Sathvik Kotapati & Muhammad Zaidi*

## Plan Tracker Reference

The **Plan Tracker** is located in the status bar situated at the bottom part of the application screen. Information regarding the activities is shown by the Plan Tracker if Super Plan identifies some activities being performed. Some of the features of the Plan Tracker are:

| Element | Description |
| --- | --- |
| **Activity Name** | Identifies the activity currently recognized by Super Plan. |
| **Time Information** | Displays time-related information associated with the activity. |
| **Progress Indicator** | Provides a visual representation of activity progress. |
| **No Activity** | Indicates that Super Plan has not recognized an ongoing activity. |

The Plan Tracker identifies daily planning information using the folder and note format which are configured in the plugin settings.

<p align="center">
  <img src="images/ref-plan-tracker.png" alt="Obsidian Super Plan Plan Tracker displaying activity information in the status bar" width="450">
</p>

<p align="center">
  <em>Figure 3. Obsidian Super Plan Plan Tracker displaying activity information in the status bar.</em>
</p>

## Mini-Tracker Window Reference

The **Mini-Tracker** is a separate window that displays information about the current activity. It can remain visible above other application windows. Here are its components with short descriptions of their features:

| Component | Description |
| --- | --- |
| **Activity Name** | Displays the activity being tracked. |
| **Circular Progress Indicator** | Visually represents activity progress. |
| **Time Display** | Shows time-related information for the current activity. |
| **Floating Window** | Allows users to move the tracker around the screen. |

The Mini-Tracker can be enabled using the **Enable Mini Tracker** option in the plugin settings.

<p align="center">
  <img src="images/ref-mini-tracker.png" alt="Obsidian Super Plan Mini-Tracker displaying activity information in a floating window" width="700">
</p>

<p align="center">
  <em>Figure 4. Obsidian Super Plan Mini-Tracker displaying activity information in a floating window.</em>
</p>

## Common Errors and Limitations

Users may occasionally encounter some errors and limitations when using Obsidian Super Plan. We have listed below the most common causes of the most frequent problems:

| Issue | Possible cause or explanation |
| --- | --- |
| `##NUM!` appears in a cell | The planning table may contain invalid input or a calculation that cannot be completed. |
| Plan Tracker displays **No Activity** | No activity is being recognized based on the configuration. |
| Daily plan is not recognized | The note may be outside the folder or may not follow the required date format. |
| Activity name auto-completion is unavailable | The required version of Dataview may not be installed or enabled. |
| **ActLen** displays an unexpected value | Value is calculated from planning information and may change when scheduled times are edited. |

---

[← Previous: Features and Settings Reference](document5.md)