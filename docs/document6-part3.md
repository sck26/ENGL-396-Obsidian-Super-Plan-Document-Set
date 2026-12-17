# Development Commands and Limitations

*By Sathvik Kotapati & Muhammad Zaidi*

## Development Commands Reference

Development commands are defined within `package.json`. Such commands are executed through a Node.js compatible environment along with the project’s package manager.

| Command | Purpose |
| --- | --- |
| `yarn install` | Install required packages needed to run the environment |
| `yarn dev` | Starts the project's configured development processes |
| `yarn typecheck` | Checks TypeScript syntax without compiling the entire project |
| `yarn lint` | Checks source code using ESLint |
| `yarn lint:fix` | Attempts to automatically fix supported linting issues |
| `yarn build` | Creates the production build of the plugin |
| `yarn release` | Builds and packages the plugin for distribution |

For example, the command:

```bash
yarn build
```

This runs the production build script that is specified in the `package.json` file.

During the build step, Vite compiles the files required by Obsidian. During the release step, `main.js`, `manifest.json`, and `styles.css` are packaged for distribution.

## GitHub Actions Build Workflow Reference

The repository includes GitHub Actions workflow configuration files that describe automated development tasks.

The `.github/workflows/build.yml` file contains the configuration for the build workflow.

| Workflow Element | Purpose |
| --- | --- |
| `name` | Identifies the current local developer workflow. |
| `on` | Conditions that trigger the repository workflow. |
| `jobs` | Automated tasks performed during execution. |
| `runs-on` | Specifies the environment used to execute a job. |
| `steps` | Lists individual actions performed during the workflow. |

The build process includes configuration of checking out the source code, configuring Node.js, installing the dependencies, and building the application.

<p align="center">
  <img src="images/dev-ref-build-workflow.png" alt="Obsidian Super Plan GitHub Actions build workflow configuration" width="800">
</p>

<p align="center">
  <em>Figure 5. Obsidian Super Plan GitHub Actions build workflow configuration.</em>
</p>

The design of the workflow configuration dictates how the code is to be tested using automation. However, the workflow configuration itself cannot guarantee the success of the build process.

## Development Limitations and Considerations

Before developing other features of the software application, the developers have to think about the constraints of the plugin and include them in the software application. Some of the main constraints that the developers have to keep in mind while using the plugin are:

| Limitation | Development consideration |
| --- | --- |
| **Incomplete scheduling algorithm** | Some scheduling parameters such as OptStart aren’t incorporated in the current documentation version |
| **No documented external REST API** | Integrations with applications such as Google Calendar require additional implementation |
| **Local file storage** | Data manipulation must use markdown files and vault systems |
| **Desktop-dependent tracker behavior** | Mini-Tracker relies on desktop window APIs and must be tested in the desktop version of Obsidian. |
| **Plugin configuration requirements** | Incorrect folder setup or configuration can prevent daily planning notes from being recognized. |

---

[← Previous: Local Data and Interface Reference](document6-part2.md)