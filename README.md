# Android-AI-Skills

**An open-source marketplace hub to share Android AI skills.**

## Android skills

**Android skills** are a dedicated repository of **AI-optimized, modular instructions** and
resources, to help agents better understand and execute specific patterns that follow the best
practices and guidance on Android development
from [developer.android.com](https://developer.android.com).

Android skills follow the [open-standard agent skills](https://agentskills.io/home) - markdown
files (SKILL.md) that provide a technical specification of a task, and **ground LLMs** with
information on specialized domains and workflows.

This repository focuses on use cases and workflows where LLMs tend to underperform, rather than
well-established areas where they are already proficient, such as basic Jetpack Compose best
practices.

To learn more, read the official documentation:

- [Android skills](https://developer.android.com/tools/agents/android-skills)
- [Android CLI](https://developer.android.com/tools/agents/android-cli)
- [Android Studio](https://developer.android.com/studio/gemini/skills)

## Available skills

| Skill | What it does |
|-------|--------------|
| [`jetpack-compose-performance`](skills/jetpack-compose-performance/SKILL.md) | Diagnoses and optimizes Jetpack Compose UI code: finds performance bottlenecks, minimizes recomposition overhead, and prevents dropped frames and UI lag. |

## Install Android skills

The Android CLI (`android skills add`) only installs skills from Google's
[Android skills repository](https://goo.gle/android-skills), so it cannot install the skills in
this repository. Use the open [`skills` CLI](https://github.com/vercel-labs/skills) instead (it
needs Node.js and Git access to this repository).

Install a specific skill into the current project:

```bash
npx skills add shady-selim/android-ai-skills --skill jetpack-compose-performance
```

Install the skills in this repository, choosing interactively which ones and for which agents:

```bash
npx skills add shady-selim/android-ai-skills
```

**Options:**

- `--skill` - Name of the skill to install. If omitted, you are asked which skills to install.
- `-a` - The agent to install the skill for, for example `-a claude-code`. If omitted, you are asked which agents to install for.
- `-g` - Install for your user account, so the skill is available across projects, instead of into the current project.

To update all installed skills or a specific one, run:

```bash
npx skills update
```

```bash
npx skills update jetpack-compose-performance
```

## Install as an agent plugin

The marketplace and the plugin are both named `android-skills`.

**Claude Code:**

```
/plugin marketplace add shady-selim/android-ai-skills
/plugin install android-skills@android-skills
```

**Codex:**

```bash
codex plugin marketplace add shady-selim/android-ai-skills
```

```bash
codex plugin add android-skills@android-skills
```

To refresh the Codex marketplace after a new release:

```bash
codex plugin marketplace upgrade android-skills
```

### Keep the Claude Code plugin up to date

Claude Code does not auto-update third-party marketplaces unless `autoUpdate` is set. To share the
marketplace, the plugin and auto-update with everyone working in a project, commit this to that
project's `.claude/settings.json` (or add it to your own `~/.claude/settings.json`, or to managed
settings for the whole organization):

```json
{
  "extraKnownMarketplaces": {
    "android-skills": {
      "source": {
        "source": "github",
        "repo": "shady-selim/android-ai-skills"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "android-skills@android-skills": true
  }
}
```

With `autoUpdate` on, Claude Code refreshes the marketplace in the background shortly after a
session starts and asks you to run `/reload-plugins` when a new version arrives. To update by hand,
run these inside a Claude Code session:

```
/plugin marketplace update android-skills
/reload-plugins
```

or from the shell, then start a new session:

```bash
claude plugin update android-skills@android-skills
```

### Install from the Claude desktop app

#### 1- Open the Code tab
<img width="286" height="73" alt="The Code tab in the Claude desktop app" src="https://github.com/user-attachments/assets/9d852e20-c3d9-4628-8546-8f64e2b4e804" />

#### 2- Go to `Plugins` -> `Add` -> `Add Marketplace`
<img width="1086" height="308" alt="Plugins, Add, Add Marketplace menu" src="https://github.com/user-attachments/assets/35fd6ac9-fe5f-4b05-b59f-25a6fdc34f31" />

#### 3- Add the repo URL `https://github.com/Shady-Selim/Android-AI-Skills` and select `-> Use ...`
<img width="538" height="327" alt="Adding the marketplace URL" src="https://github.com/user-attachments/assets/e067657d-0f13-497e-a5b0-3339e7afda53" />

#### 4- Click `Sync`
<img width="525" height="360" alt="Sync button" src="https://github.com/user-attachments/assets/b2599aab-eb95-4e5a-ae06-da25c909c9e9" />

#### 5- Click `Add to this computer`
<img width="788" height="233" alt="Add to this computer button" src="https://github.com/user-attachments/assets/90b81044-42a4-4275-a437-a437dd33e298" />

#### 6- Agree, and the skills are ready to use in any project
<img width="838" height="328" alt="Installed plugin" src="https://github.com/user-attachments/assets/6abc13ee-4b43-4a18-8c8c-fac149ab8e34" />

## Activate skills

Your agent automatically activates skills that are relevant to your task. To use a skill, prompt your agent to complete a task that is related to the skill, for example "Find why this Compose screen recomposes too often." The agent should automatically find and use the skill if it has been installed.

## Contributing

Contributions are welcome, through issues and pull requests:

- **Feedback, bugs and skill requests:** open a [GitHub issue](https://github.com/Shady-Selim/Android-AI-Skills/issues).
- **New skills or changes to existing ones:** open a pull request. Each skill lives in its own
  folder, `skills/<skill-name>/SKILL.md`, with optional supporting files under
  `skills/<skill-name>/references/`. Add new skills to the [Available skills](#available-skills) table.

> **Maintainers:** agents only pick up a new release when the plugin version changes. Bump
> `version` in both `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` in every PR that
> changes a skill, otherwise users stay on their cached copy:
>
> ```json
> {
>   "name": "android-skills",
>   "version": "0.0.2",
>   ...
> }
> ```

## License and attribution

This repository is licensed under the [Apache License 2.0](LICENSE).

The `jetpack-compose-performance` skill is adapted from Google's
[Android skills](https://goo.gle/android-skills), © Google LLC, licensed under the Apache License 2.0.

## Disclaimer

AI can make mistakes, so always double-check the results.
