# Frequently Asked Questions

*By Sathvik Kotapati & Muhammad Zaidi*

## Installation and Setup

<details class="faq-item">
  <summary>Why Super Plan does not appear in my Obsidian community plugins?</summary>
  <div class="faq-answer">
    <p>Please make sure you have <code>main.js</code>, <code>manifest.json</code> and <code>styles.css</code> located in the <code>.obsidian/plugins/obsidian-super-plan/</code> folder. Relaunch Obsidian and make sure that community plugins are enabled.</p>
  </div>
</details>

<details class="faq-item">
  <summary>Why Super Plan doesn't recognize my daily planning note?</summary>
  <div class="faq-answer">
    <p>Please make sure your daily planning note is located in the folder set up at the <strong>Daily Plan Note Folder</strong> option and has a proper filename format specified at <strong>Daily Plan Note Format</strong> option in plugin settings.</p>
  </div>
</details>

<details class="faq-item">
  <summary>How do I create a new planning table?</summary>
  <div class="faq-answer">
    <p>Use Obsidian command palette with the '<strong>Insert new plan</strong>' command.</p>
  </div>
</details>

## Planning and Activity Tracking

<details class="faq-item">
  <summary>What does <code>##NUM!</code> mean in my planning table?</summary>
  <div class="faq-answer">
    <p>It is an error which means the calculation couldn't be made or there are incorrect data in your planning table. For example, it appears if the start time of some activity is incorrect, if there are no durations set for some actions.</p>
  </div>
</details>

<details class="faq-item">
  <summary>Why Plan Tracker shows 'No Activity'?</summary>
  <div class="faq-answer">
    <p>Maybe your activities are not recognized as ongoing by Super Plan. Please make sure that your daily planning note is recognized and your activities have proper time information.</p>
  </div>
</details>

<details class="faq-item">
  <summary>Why am I unable to change ActLen values manually?</summary>
  <div class="faq-answer">
    <p><strong>ActLen</strong> value is calculated by the plugin depending on data from the planning table. The changes are to be done in the corresponding scheduling fields.</p>
  </div>
</details>

<details class="faq-item">
  <summary>Why doesn't Mini-Tracker window pop up?</summary>
  <div class="faq-answer">
    <p>Check if <strong>Enable Mini Tracker</strong> is enabled in your settings and you use the desktop version of Obsidian.</p>
  </div>
</details>

<details class="faq-item">
  <summary>Why activity name autocompletion is not working?</summary>
  <div class="faq-answer">
    <p>Activity name autocompletion uses modified Dataview plugin version. Ensure that you have the necessary plugin version installed.</p>
  </div>
</details>

## Compatibility and Integrations

<details class="faq-item">
  <summary>Is Super Plan available on mobile devices?</summary>
  <div class="faq-answer">
    <p>Super Plan can be used on devices other than desktop, however some of the features (like Mini Tracker) may require desktop usage.</p>
  </div>
</details>

<details class="faq-item">
  <summary>Can I integrate Super Plan with Google Calendar or other programs?</summary>
  <div class="faq-answer">
    <p>At the moment, there is no REST API or webhooks provided by Super Plan. The connection of the plugin to other programs should be implemented by developer inside the plugin.</p>
  </div>
</details>

---

## Related Documentation

- [Installation and Setup](document3.md)
- [Creating and Managing Schedules](document3-part2.md)
- [Tracking Daily Activities](document3-part3.md)
- [Features and Settings Reference](document5.md)
- [Tracking and Troubleshooting Reference](document5-part2.md)
- [Developing with Obsidian Super Plan](document4.md)