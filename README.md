# Project Pilot

Project Pilot is a lightweight Agent Skill for keeping complex projects reliable across conversations. It stores only minimal project state, lets a fresh conversation resume without asking the user to repeat the background, asks only questions that materially affect the outcome, and leaves final acceptance to the user.

## What it solves

- Long projects outgrow a single conversation.
- A fresh agent may misunderstand previous decisions.
- Repeated fixes can drift away from the user's expectation.
- Users receive a lot of output but still do not know what to do next.

Project Pilot keeps two small files in the working project:

```text
agent-project/
├── project.md
└── status.md
```

Parallel task files are added only when multiple conversations are actually working at the same time.

`project.md` holds stable background and constraints. `status.md` is a present-tense handoff for the next agent, not an activity log. Its recommended order is:

1. current work unit;
2. current state;
3. verification;
4. blockers or risks;
5. next action and acceptance state;
6. optional changelog at the bottom.

Keeping the changelog last prevents a fresh agent from mistaking historical achievements for current context or reconstructing the next task from old work. Durable facts belong in `project.md`; only recent milestones that still explain the present should remain in the changelog.

## Example use

You do not need a fixed command. Describe the result naturally:

> I need to add configurable approval rules across an existing frontend and backend. Use this skill to manage the process; I only want to review the result and answer questions that materially affect it.

The agent should inspect the existing workspace, create minimal state, execute verifiable work units, and clearly state what you need to do next.

## Install as a universal Agent Skill

```bash
npx skills add LeonWu610/project-pilot --skill project-pilot
```

This repository follows the open [Agent Skills specification](https://agentskills.io/specification).

## Install in Codex

Yes, this repository can be used in Codex.

### Option A: ask Codex to install the skill

In Codex, invoke `$skill-installer` and ask:

```text
Install the project-pilot skill from
https://github.com/LeonWu610/project-pilot/tree/main/plugins/project-pilot/skills/project-pilot
```

Codex installs GitHub skills into its user skill directory. If the skill does not appear immediately, restart Codex.

### Option B: install the Codex plugin marketplace

This repository also contains a Codex plugin and marketplace manifest. In the Codex CLI, run:

```bash
codex plugin marketplace add LeonWu610/project-pilot
```

Then open the plugin directory in Codex or the ChatGPT desktop app, select the **Project Pilot** marketplace, and install the **Project Pilot** plugin.

To receive later marketplace updates:

```bash
codex plugin marketplace upgrade project-pilot-marketplace
```

The exact marketplace name shown by Codex can be checked with:

```bash
codex plugin marketplace list
```

## Repository structure

```text
project-pilot/
├── .agents/plugins/marketplace.json
├── plugins/project-pilot/
│   ├── .codex-plugin/plugin.json
│   └── skills/project-pilot/SKILL.md
├── LICENSE
└── README.md
```

- `SKILL.md` is the portable workflow used by Agent Skills-compatible clients.
- `.codex-plugin/plugin.json` packages the same skill for Codex distribution.
- `.agents/plugins/marketplace.json` lets Codex add this GitHub repository as a plugin marketplace.

## Publish this repository on GitHub

1. Sign in to [GitHub](https://github.com/).
2. Click the **+** menu in the upper-right corner and choose **New repository**.
3. Set the repository name to `project-pilot`.
4. Choose **Public**.
5. Do not initialize it with another README, license, or `.gitignore`; those files already exist here.
6. Create the repository.
7. On the empty repository page, choose **uploading an existing file**.
8. Upload the *contents* of this folder, including the hidden `.agents` directory. If the browser does not preserve hidden folders, use GitHub Desktop or Git from a terminal instead.
9. Commit the upload to the `main` branch.

For GitHub Desktop, create or add a local repository using this folder, publish it as `project-pilot`, and make sure **Keep this code private** is unchecked.

## Updating

Edit the skill and plugin version together, commit the changes, and push them to `main`. Keep the repository skill and any locally installed development copy synchronized. Use semantic versions such as:

- `0.1.0`: first public preview
- `0.2.0`: compatible feature improvements
- `1.0.0`: stable release

Creating a GitHub Release is optional but useful for stable milestones.

## Privacy and safety

Project Pilot contains no network client, executable scripts, credentials, telemetry, or company-specific dependency. Before publishing changes, verify that no private repository names, internal URLs, tokens, cookies, or local absolute paths were added.

## License

MIT. You may use, modify, and redistribute the skill under the terms in `LICENSE`.
