# Navigating Obsidian Super Plan

## Introduction

Obsidian Super Plan is a free and open source Obsidian plugin which allows you to schedule your daily tasks, manage your time and track your productivity. It makes use of the note taking and planning functionality that Obsidian provides.

This is an instruction guide for beginner Obsidian users who know the app fairly well and have never used the Super Plan plugin. The aim is to walk you through the process of installing the plugin, creating your first daily schedule, editing your activities and tracking your progress.

## Installing and Setting Up Obsidian Super Plan

Make sure that Obsidian is already installed on your computer, and that you have created an Obsidian vault, which is basically just a folder where all of your notes in Obsidian are kept. You would also require an internet connection in order to download the Super Plan Plugin from GitHub.

The steps for installing the Super Plan plugin are the following:

1. Run the Obsidian software. Choose the vault where you want to arrange your schedule.
2. Open the [GitHub Repository](https://github.com/Z233/obsidian-super-plan) of the Obsidian Super Plan.
3. From the **Releases** tab, select the most recent version available.
4. Click and download these files: `main.js`, `manifest.json`, and `styles.css` under the **Assets** section.
5. From the Obsidian vault, navigate to `.obsidian/plugins`.
6. If the plugins folder does not exist, create it inside the `.obsidian` folder.
7. Create an `obsidian-super-plan` folder and add the downloaded files into it.
8. Restart the Obsidian software and choose **Settings → Community plugins**.
9. Find the Super Plan plugin in the list of other plugins and activate it.

<div class="check-box">
  <strong>Check:</strong> The activated plugin should be visible in settings under community plug ins in Obsidian as shown below:
</div>

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.10.39 PM.png" alt="Obsidian community plugin settings with Super Plan enabled" width="700">
</p>

<p align="center">
  <em>Figure 1. Obsidian community plugin settings with Super Plan enabled.</em>
</p>

### Customizing the Plugin

To customize the plugin, follow these steps:

1. Go to **Settings** in Obsidian.
2. Browse the settings menu and click on **Super Plan**.
3. Select **Daily Plan Note Folder**.
4. Click on the folder where you want your daily plan notes to be saved. E.g., Create a folder named Daily Plans in your vault.
5. Select **Daily Plan Note Format**.
6. Enter `YYYY-MM-DD` to arrange your daily notes by dates.

<div class="check-box">
  <strong>Check:</strong> Now, Super Plan should be configured to acknowledge any of the planning notes made on a day-to-day basis and stored in the folder in the required format.
</div>

## Creating Your First Daily Schedule

Another feature of Obsidian Super Plan is the **planning table**. Planning tables enable people to schedule activities for a particular period and allocate time to each task. Contrary to a conventional to-do list, the planning table shows the schedule of the person.

For instance, a college student may need to schedule activities such as going to class, doing assignments and having break times. Inclusion of the activities in the planning table enables one to come up with an effective daily schedule.

The following are the procedures to create a daily schedule:

1. Open the Obsidian application and go to the folder that has been set up to save daily plans.
2. Create a note and name it according to the file format that has been set in the plugin settings.
3. Move the cursor to the area within the note where the planning table will be created.
4. Open the Obsidian **Command Palette** using the `Cmd + P` key in Mac and `Ctrl + P` in Windows.
5. Search for the **Insert new plan** command and click it.

<div class="check-box">
  <strong>Check:</strong> Verify that the planning table appears in your note, as shown in Figure 2.
</div>

The new planning table includes a beginning row and an ending row, and there are other activities that the user can add in between.

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.11.03 PM.png" alt="Obsidian Super Plan planning table after inserting a new daily plan" width="700">
</p>

<p align="center">
  <em>Figure 2. Obsidian Super Plan planning table after inserting a new daily plan.</em>
</p>

### Adding Activities

In order to add activities to your schedule:

1. Click on the cell in the **Activity** column which is empty.
2. Write down the name of the activity to be added.
3. Click on the corresponding **Start** or **Length** column.
4. Enter the time of starting or the duration of the activity.
5. Use the `Tab` button to proceed to the next cell.
6. Use the `Enter` button to proceed to the next activity.
7. Repeat these steps until you finish adding all the activities to your schedule.

For example, in order to add a class which starts at 10:30 AM and runs for 50 minutes, edit the Activity cell and enter 10:30 into the Start column and 50 into the Length column to indicate a 50 minute activity.

<div class="check-box">
  <strong>Check:</strong> Now your schedule will include all the activities and their durations as it is shown in Figure 3.
</div>

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.11.37 PM.png" alt="Example daily schedule showing activities, start times, and planned time blocks" width="700">
</p>

<p align="center">
  <em>Figure 3. Example daily schedule showing activities, start times, and planned time blocks.</em>
</p>

## Modifying Activities and Managing Your Schedule

Schedules do not necessarily adhere to the initial plans for various reasons. It could be that an assignment takes more time than initially expected or a class ends sooner than predicted. With Obsidian Super Plan, you can edit your current planning table to account for any unexpected changes.

In order to edit an activity, you need to:

1. Navigate to the note which contains your daily planning table.
2. Identify the activity you wish to edit.
3. Click on the cell where the information about the activity is stored.
4. Change the name of the activity, starting time, or planned duration for the activity
5. Switch to another cell in order to end the editing process.

<div class="check-box">
  <strong>Check:</strong> Ensure that the new data has been entered into the planning table, as illustrated in Figure 4.
</div>

Editing your planning table can also be done using the keyboard shortcuts. `Tab` switches cells forwards while `Shift + Tab` switches backwards. The `Enter` key can help switch forward and add activities to the schedule where necessary.

It should be noted that users must not manually edit the **ActLen** field since it is calculated by the plugin automatically.

> **Note:** If there is a number such as `##NUM!` displayed in the cell, you should fix the data inside the field which is causing this error.

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.12.02 PM.png" alt="Modifying an existing activity in the Obsidian Super Plan planning table" width="700">
</p>

<p align="center">
  <em>Figure 4. Modifying an existing activity in the Obsidian Super Plan planning table.</em>
</p>

## Tracking Daily Activities

After scheduling the planning table, a user can monitor his/her activities by making use of Super Plan tracker functionality. **Plan Tracker** is one of the functionalities present in the plugin, which will display the current activity information on the status bar of Obsidian.

Plan Tracker can be very useful for those users who wish to learn about the ongoing activities but do not want to go into the planning table.

The steps for monitoring your activities by making use of Plan Tracker include:

1. Launch the Obsidian software and navigate to the planning note for the day.
2. Ensure that the activities and time allocated for the activities are recorded in the planning table.
3. Identify the status bar which appears at the bottom of the Obsidian application.
4. Locate the **Plan Tracker** from the status bar.
5. Take a look at the name of the activity and its progress.

<div class="check-box">
  <strong>Check:</strong> When the Super Plan detects the occurrence of this activity, the details of this activity are displayed in the status bar as illustrated in Figure 5 below. In case no activity is detected, then the status bar can display “No Activity.”
</div>

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.12.27 PM.png" alt="Obsidian Super Plan activity information displayed in the status bar" width="700">
</p>

<p align="center">
  <em>Figure 5. Obsidian Super Plan activity information displayed in the status bar.</em>
</p>

## Monitoring Activities with the Mini-Tracker Window

Another feature of Obsidian Super Plan is the **mini-tracker window**, which enables users to track their ongoing activities regardless of the current application being utilized.

Unlike the planner table, the mini-tracker is a special window that remains opened during the user’s work with other applications. For instance, if a student works on his/her assignment, he/she may leave the mini-tracker window open and use it to check the ongoing activity from time to time without switching to Obsidian.

To use mini-tracker window, you need to perform the following actions:

1. Launch Obsidian and then go to **Settings**.
2. Then open **Super Plan** plugin settings.
3. Make sure the **Enable Mini Tracker** option is checked.
4. Now switch to the daily plan notes file.
5. Find the window containing Mini-Tracker that appears in another window
6. Then drag the Mini-Tracker to the desired location on your screen.
7. See activity details while working on Obsidian or any other application.

<div class="check-box">
  <strong>Check:</strong> Mini-Tracker will display activity details in a new window as shown in Figure 6.
</div>

> **Note:** The mini-tracker gives users an opportunity to see the activity information while working with another application.

<p align="center">
  <img src="images/Screenshot 2026-12-08 at 5.12.46 PM.png" alt="Obsidian Super Plan mini-tracker window displaying an ongoing activity" width="450">
</p>

<p align="center">
  <em>Figure 6. Obsidian Super Plan mini-tracker window displaying an ongoing activity.</em>
</p>

## Conclusion

By following the instructions in this guide, users will be able to install and use Obsidian Super Plan, create and modify daily planning tables, and monitor their activities using the Plan Tracker and mini-tracker windows.

There are certain aspects that will make it easier for you to schedule your tasks and time on Obsidian. There is a Planning Table that will provide a summary of all the tasks that have been scheduled and the time taken for each of them. The Plan Tracker and mini-tracker will help in tracking the progress.