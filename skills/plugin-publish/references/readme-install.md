# README install section

A snapshot of common install flows. Prefer the marketplace README where it differs. Fill in the placeholders from the user's settings. Include only the platforms the user chose, and drop the marketplace-based ones if there is no marketplace.

Structure in the plugin's README (match the user's other plugins): `## Install`, then one `###` per platform, in this order.

### Claude Code
````markdown
```sh
claude plugin marketplace add <marketplace-repo>
claude plugin install <plugin>@<marketplace>
```
````

### Claude app (desktop and web)
```markdown
1. Open **Customize** in the left sidebar and go to the **Plugins** tab.
2. Click **Add**, then select **Add marketplace**.
3. Choose **Add from a repository** and enter `<marketplace-repo>`.
4. Back in the **Plugins** tab, open **Discover**, select **<plugin>** from the **<marketplace>** marketplace, and click **Add**.
```

### Codex
````markdown
```sh
codex plugin marketplace add <marketplace-repo>
codex plugin add <plugin>@<marketplace>
```
````

### ChatGPT app
```markdown
1. Add the marketplace using the terminal command in the Codex section above.
2. Restart the ChatGPT desktop app.
3. Select **ChatGPT**, choose **Work**, and open **Plugins**.
4. Select the **<marketplace>** marketplace, choose **<plugin>**, and install it.
5. Start a new chat to use the plugin.
```

### Antigravity
````markdown
Antigravity does not support third-party marketplaces, so install straight from the repository:

```sh
agy plugin install https://github.com/<handle>/<repo>
```

This installs the plugin globally. To use it in a single workspace instead, clone the repository into `<project-root>/.agents/plugins/<plugin>/`.
````

### Gemini app and skill uploads in Claude / ChatGPT
Wording is in `chat-apps.md`.

### Other agents (skills CLI)
````markdown
`npx skills` supports Claude Code, Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot, and other agents. Run it with `npx` or `bunx` and let it detect installed agents:

```sh
npx skills add <handle>/<repo>
bunx skills add <handle>/<repo>
```

This installs the skills only. [Name what is not installed: hooks, mods, MCP servers, and how to set those up if possible.]
````

## Notes to add when they apply
- Hooks in the plugin: on Codex they must be trusted once in `/hooks` and again after any change.
- Plugin-only features (hooks, mods, MCP) are not installed by `npx skills` / `bunx skills`; say so under "Other agents".
- Do not document a platform the plugin does not support just because it is in this snapshot.
