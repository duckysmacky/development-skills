# Chat apps: Claude desktop/web, ChatGPT, Gemini

Last checked December 2026. Menus and plan limits change, so reopen the source pages before writing install steps.

## Which skills suit them
A skill suits chat apps if it works from the conversation and attached files. It does not if it needs a local repository, shell, git, hooks, MCP servers or local paths. Scripts must run without internet access. Say which skills suit, and document these platforms only for them.

## Portability
- Frontmatter `name` (lowercase, digits, hyphens, max 64) equals the folder name; `description` max 1024 characters.
- Everything the skill needs is inside its folder. No Claude-only syntax such as `${CLAUDE_SKILL_DIR}`.
- Gemini rejects some file types (including `.ts`, `.rb`, `.sql`, nested archives) and uploads over 100 files or 100 MB.

## Zip (README step; do not commit zips)

```sh
cd skills && zip -r <skill>.zip <skill>
```

## README wording

### Claude app
A plugin install through the marketplace (see `readme-install.md`) is preferred. For a single skill:

1. Turn on **Code execution and file creation** in **Settings > Capabilities**.
2. Open **Customize**, then **Skills**.
3. Select **Add**, then **Upload skill**, and choose the ZIP.

Some versions show **Plugins** in the sidebar and **Upload plugin** in the menu.
Source: https://claude.com/docs/skills/how-to

### ChatGPT app
Skill upload is limited to eligible Business, Enterprise, Healthcare and Edu workspaces; say so in the README. Personal accounts use the plugin route in `readme-install.md`.

1. Select **Plugins** in the sidebar and open the **Skills** tab.
2. Select **Add**, then **Upload from your computer**.

Source: https://help.openai.com/en/articles/20001066-skills-in-chatgpt

### Gemini app
Web and Mac app only for upload; personal accounts, 18+. No plugins or marketplaces, one skill per upload.

1. On [gemini.google.com](https://gemini.google.com), open **Customize** (under **More** if hidden), then **Skills**.
2. Click **Create**, then **Upload**, and select the ZIP, the skill folder or `SKILL.md`.
3. Review and click **Create**. Invoke the skill with `/` in a chat.

Source: https://support.google.com/gemini/answer/17094296
