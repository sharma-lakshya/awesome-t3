# Customize T3 Code

[← Back to the awesome-t3 index](../README.md)

Start with a palette or a shortcut. For executable add-ons, compare your build in **About T3 Code** with the add-on’s requirements and the [official release notes](https://github.com/pingdotgg/t3code/releases).

## Choose the right surface

| Goal | Start here | Scope and trade-off |
| --- | --- | --- |
| Colors, light/dark mode, typography and motion | In Settings → Appearance, use **Create theme** to edit a palette or import T3 Code or VS Code theme JSON | Per device/browser. Export a theme to share it. VS Code imports also supply syntax colors. [Appearance docs](https://t3.codes/docs/appearance) |
| Sidebar content or arrangement | Settings → Appearance for thread rows. Use drag, pin, and grouping controls to organize the sidebar. | An agent on the server machine in Full access can also arrange thread rows. Later device edits win. [Appearance](https://t3.codes/docs/appearance), [threads](https://t3.codes/docs/thread-sidebar) |
| Shortcuts | Settings → Keybindings | Search commands and defaults, assign a shortcut, or use its row menu to unassign or reset. `mod` is Cmd on macOS and Ctrl on Windows/Linux. Browser and OS reservations can override shortcuts. [Keybindings](https://t3.codes/docs/keybindings) |
| Styling beyond palette colors | Custom CSS in the theme editor | CSS ships in theme exports. Prefer documented `data-` attributes to changing class names. CSS can hide controls. T3 Code blocks external CSS resources. [Appearance](https://t3.codes/docs/appearance) |
| A different interface or sidebar feature | Desktop custom frontend | A full trusted frontend build or compatible development server replaces the interface and must match the installed app and server. [Custom frontends](https://t3.codes/docs/custom-frontends) |
| A project tool alongside chat | Project `t3.json` action with `previewUrl` | Runs a command and shows the local web app in the desktop preview panel. [Project actions](https://t3.codes/docs/t3-json) |
| Agent capabilities | Provider plugins, T3 tools, MCP servers, or skills | These are separate mechanisms with different permissions and installation scopes. See below. |

**Native desktop extensions.** The upstream [plugin discussion](https://github.com/pingdotgg/t3code/discussions/23574) describes a build-specific prototype. Check the release notes for extension support in your build.

## A reversible first customization

1. Open **Settings → Appearance**, note your current theme and mode, and choose **Create theme**. Change one palette color and preview it in light and dark modes.
2. Save it under a new name and export its JSON as a backup. You can also import a T3 Code or VS Code theme in the same editor. Inspect any included custom CSS before using a shared theme. [Appearance docs](https://t3.codes/docs/appearance)
3. Try your theme in an ordinary thread and check contrast, code, and the sidebar. Switch back to the original theme if it is uncomfortable. The theme picker opens with `Cmd+Option+A` on macOS or `Ctrl+Alt+A` on Windows/Linux. If CSS hides the UI, use that shortcut or run `t3 theme set t3-chat` on the server. [Recovery instructions](https://t3.codes/docs/appearance)
4. Optionally adjust thread rows in Appearance or choose a shortcut in **Settings → Keybindings**. Test it in the part of the app where you intend to use it. Reset the binding from its row menu if it conflicts. [Keybindings](https://t3.codes/docs/keybindings)

For agent-generated themes, the [appearance guide](https://t3.codes/docs/appearance) explains environment themes. Local web and desktop clients can track updates or duplicate the theme into an independent copy.

## Codeful customization

**Custom frontend.** Save unsent work, then choose **View → Use Custom Frontend…** and enter a trusted build folder containing `index.html` or a compatible development-server URL. The window reloads. Start a fork from the release tag matching your installed app where possible. Desktop bridge and server changes can break mismatched builds. Use **View → Restore Bundled Frontend** to recover. A frontend has desktop permissions, including access to conversations and connected environments and the ability to run commands. Review the source, dependencies, build steps and subsequent updates as code you are choosing to trust. [Official setup and recovery](https://t3.codes/docs/custom-frontends)

**Preview panel mini apps.** Add a script to the repository-root `t3.json`, retaining existing settings. For example, after inspecting and installing a project’s own dependencies, an existing local dev server might be exposed as:

```json
{
  "$schema": "https://t3.codes/schema/t3.json",
  "scripts": [
    {
      "name": "Dev",
      "command": "npm run dev",
      "previewUrl": "http://localhost:3000",
      "autoOpenPreview": true
    }
  ]
}
```

Run **Dev** from the scripts menu. Adjust the command and port to the actual app. The command executes on the environment hosting the project, and a shared `t3.json` can affect teammates. Inspect commands and automatic worktree/settlement hooks before running or accepting them. Stop the terminal process and remove the action to undo. Project overrides can take precedence over the file. [Schema and action behavior](https://t3.codes/docs/t3-json)

**Provider extensions.** Provider plugins extend the agent harness. T3 uses the existing Claude Code installation and its plugins. Pi retains its own extensions and skills, with supported dialogs and status shown in T3. Check the selected provider's documentation and installation scope, and review any plugin's code and requested permissions. [Claude](https://t3.codes/docs/providers-claude), [Pi](https://t3.codes/docs/providers-pi)

**T3 tools, MCP and skills.** T3's own tools let an agent interact with T3 features. MCP connects external tool servers. Skills supply reusable instructions and sometimes scripts. In **Settings → Tools**, inspect server configuration and choose what to enable. Existing agent servers can be copied into T3's list. Credentials and OAuth may need to be supplied again. Keep tokens in environment references or the secret store. Review a server's command, network destination, and requested access. Check each skill's instructions and scripts, source, and project versus user scope before installing. Remove or disable a server or skill to undo. [MCP servers and skills](https://t3.codes/docs/tools)

## Community examples

Compatibility notes come from project maintainers. Check their current instructions before installation.

- [T3 Themes](https://github.com/chadhs/t3-themes) — **community theme gallery**. Its README describes copying JSON into the theme importer and validates submissions against a T3 theme parser. Inspect the CSS and preview it in your installed build before applying.
- [t3code-extensions](https://github.com/maddada/t3code-extensions) — **preview apps and agent skills**. The author labels several packages ready and documents `t3.json` actions that start local servers. Pairing is optional for some actions and grants an orchestration credential. Inspect the app and its access before pairing. The README says the embedded preview is desktop-only.
- [T3 Usage Monitor](https://github.com/cl4uneck/t3-usage-plugin) — **custom frontend, version-specific**. Its README identifies the v0.9.2 prebuilt as targeting T3 Code 0.1.18.
- [t3-usage-card](https://github.com/augiefra/t3-usage-card) — **macOS custom frontend patch**. The author says it was last checked against T3 Code 0.1.17 and requires a matching upstream release tag. Its optional updater runs in the background. Review the patch and installer, and follow the project's separate updater removal steps as well as restoring the bundled frontend.
