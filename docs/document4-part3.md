# Building and Testing the Plugin

*By Sathvik Kotapati & Muhammad Zaidi*

## Building and Testing Changes to the Plugin

If there is an update on the source code whereby the code for integrating the plugin into the app is done, then it is time to test and implement those changes. The Obsidian platform runs the JavaScript code of the plugin; therefore, the changes done need to be compiled from the TypeScript source code.

To build and test the plugin, follow these steps:

1. Open the Super Plan repository in your code editor
2. Locate the source files relevant to your integration that you identified in the previous sections

   As an example, when integrating Super Plan with Google Calendar, it is essential to ensure that the name of the event, its starting time, and the duration are correctly entered. At the same time, it is important to ensure that all the previously available planning and tracking features are working.

3. Make the intended change and save the file
4. Open a terminal in the repository directory
5. Run the project's type-checking command:

   ```bash
   yarn typecheck
   ```

6. Run the linting command to check for code-style issues:

   ```bash
   yarn lint
   ```

7. Build the plugin using the following command:

   ```bash
   yarn build
   ```

8. Check the terminal output for any errors
9. If the build succeeds, copy `main.js`, `styles.css`, and `manifest.json` into `.obsidian/plugins/obsidian-super-plan/` in your test Obsidian vault.
10. Reload Obsidian and verify that Super Plan is enabled
11. Open a daily planning note and test the functionality you created

<div class="check-box">
  <strong>Check:</strong> The updated plugin should load within Obsidian, allowing the developer to determine whether the intended change works correctly.
</div>

<p align="center">
  <img src="images/dev-build-testing.png" alt="Building Obsidian Super Plan and testing the modified plugin in a development vault" width="700">
</p>

<p align="center">
  <em>Figure 5. Building Obsidian Super Plan and testing the modified plugin in a development vault.</em>
</p>

<div class="check-box">
  <strong>Verification step:</strong> Verify that the new plugin does not create any problem with the existing functionalities in Obsidian.
</div>

## Reviewing Development Limitations

Before integrating Super Plan with another application, you should know the limitations of the plugin.

- Super Plan does not include a built-in REST API or webhooks. If you want to integrate Super Plan with Google Calendar, you must implement custom API calls within the plugin.
- Tracking features such as the Mini-Tracker only work on desktop versions of Obsidian. Keep these limitations in mind while selecting the interface elements.

In the process of checking whether or not your integration is working properly, ensure that it functions within your planned environment without disrupting other processes.

<div class="check-box">
  <strong>Check:</strong> Identify any additional dependencies, API requirements, and platform limitations that you need to account for before implementing your integration.
</div>

---

[← Previous: Planning Data and UI Integration](document4-part2.md)