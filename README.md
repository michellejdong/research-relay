# Research Relay

Research Relay is a desktop and web dashboard for research projects, AI conversations, and project records. Give each project a place for its deadlines, work sessions, reading, correspondence, and results from multiple AI tools.

[Open the web workspace](https://research-relay-workspace.crafty-boot-5238.chatgpt.site) · [Download the macOS app](https://github.com/michellejdong/research-relay/raw/refs/heads/main/Research-Relay-macOS.zip) · [Download the source](https://github.com/michellejdong/research-relay/raw/refs/heads/main/Research-Relay-source.zip)

## Screenshots

These views show the public example workspace.

### Overview

![The Research Relay example workspace with project cards, AI conversation counts, and upcoming deadlines](docs/screenshots/overview.jpg)

### Project conversations

![Conversations tab showing a completed ChatGPT conversation and controls to link a chat or run a prompt](docs/screenshots/project-conversations.jpg)

### Plan & progress

![Project plan with task completion, deadlines, next steps, and logged work sessions](docs/screenshots/project-plan.jpg)

### Read later

![Reading list with topic, urgency, and review-status filters and a saved physics paper](docs/screenshots/read-later.jpg)

## Get started

1. Open the web workspace and explore the example dashboard. Sign in with ChatGPT to open your own workspace. **Getting started** in the sidebar walks through the main features.
2. Create a project under **Projects**. Add a due date, status, and next steps. Under **Chat matching keywords**, enter terms or phrases you use in conversations about the project.
3. Open a project and add a task in **Plan & progress**, save a paper in **Notes & reading**, or use **Link chat** in **Conversations** to attach an existing discussion.
4. Use **Settings → Appearance** to choose a theme or set a custom accent color.

### Web and desktop options

| Option | How to open it | Where records live |
| --- | --- | --- |
| Browser | Open the web workspace and sign in. | Your signed-in Research Relay workspace. |
| Installed web app | Choose **Install desktop app** in the sidebar and follow your browser’s instructions. | The same signed-in workspace, in a standalone window. |
| macOS app, synced | Unzip the macOS download, open **Research Relay.app**, and sign in. The app opens the synced workspace by default. | The same signed-in workspace as the browser. |
| macOS app, local | In the macOS app, choose **Research Relay → Open Local Workspace**. | A separate workspace on your Mac. Choose **Open Synced Workspace** to return to the hosted workspace and API integrations. |

The downloadable macOS build is for **Apple silicon** and requires **macOS 15 or later**.

## Work inside a project

| Tab | What you can do |
| --- | --- |
| **Conversations** | The project opens here. See linked chats and model runs with their status and last activity. |
| **Plan & progress** | Prioritize tasks, set due dates, mark items complete, log work sessions, and update the next milestone. |
| **Notes & reading** | Keep meeting notes, reading items, and email follow-ups with the project. |
| **Repositories** | Link GitHub and Overleaf, create a private repository, or commit a text file. |
| **Sharing** | Set a sharing rule and review result handoffs to other AI providers. |

## AI conversations and model runs

### Link a conversation or compare models

Use **Link chat** to save a conversation or notebook URL. Add its provider, status, last activity, context, and result as needed. This works for ChatGPT, Codex, Claude, Gemini, Perplexity, NotebookLM, Muse, and other tools. A linked conversation’s status and result come from the details you enter. Leave its project blank to review suggested matches in the **Chat inbox**. Relay uses the title and context alongside project titles and matching keywords.

For a live comparison, add your own API keys for **OpenAI, Claude, Gemini, or Perplexity** under **Integrations**. From **Conversations → Run a prompt**, choose up to eight provider and model combinations and select **Start selected runs**. Each model receives the same prompt and has its own result, status, and usage record. To ask a follow-up, open a completed run and continue it. Each selected model receives the previous result and your new message.

### Share a result

Open a conversation to share its result manually, or set a rule under the project’s **Sharing** tab.

| Sharing mode | What happens |
| --- | --- |
| **Manual** | Choose a result and destination when you are ready. You can copy it into another tool. |
| **Ask for approval** | Completed results create handoffs for review. Approve an eligible handoff to send it to a connected API, or copy the text into the destination yourself. |
| **Automatic** | Eligible completed results go to the selected connected API. Destinations with a link-only workflow use a copy handoff. |

**AI usage** shows recorded runs, input and output tokens, and charges where recorded. Live runs capture usage returned by the provider. Choose **Log usage** to record outside activity and **Set a limit** to see progress against a run, token, or dollar target over an optional date range.

## Reading, meetings, and follow-ups

- **Read later** saves papers, posts, forms, and other URLs with editable categories, topic labels, urgency, and review status. To save directly from your browser, open **Read later → Quick capture** in the signed-in web workspace and drag **Save to Research Relay** to your bookmarks bar. On an HTTPS page, the bookmark captures its title, URL, and description. Capturing a saved URL again preserves your edits to the existing record.
- **Meetings** keeps participants, notes, action items, and photo attachments with a project.
- **Email follow-ups** keeps drafts, reply status, deadlines, and links to original messages. Use the original link or the Gmail drafts shortcut to pick up the thread in your mail app.

Choose **Settings → Export JSON** to download workspace records and saved text. The export includes meeting photo references. The image files are stored separately. The local macOS workspace keeps its records and photos under `~/Library/Application Support/Research Relay/`.

## GitHub, Overleaf, and provider projects

1. **GitHub.** Connect a token with repository administration and contents permissions under **Integrations**. In a project’s **Repositories** tab, link an existing repository or choose **Create private repository**. **Settings → Preferences → Private GitHub repositories** controls automatic creation for projects that need a repo. Making a repository public requires a separate confirmation.
2. **Overleaf.** Link the project editor in **Repositories**. For a new Overleaf project based on a GitHub repository, commit a LaTeX entry point such as `main.tex`, then choose **New project → GitHub repo** in Overleaf. Use **Integrations → GitHub** in Overleaf to push and pull. GitHub sync requires an eligible Overleaf plan. [Overleaf GitHub sync guide](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization)

Attach provider project URLs, such as a ChatGPT Project, Claude Project, Gemini Gem, Perplexity Space, or NotebookLM notebook, to the corresponding Relay project. Assisted setup gives you project details to copy into consumer services. The **Create and link notebook** action supports Gemini Notebook Enterprise with a configured Google Cloud project, the project number and region, and a short-lived access token used for that request. [Google Cloud notebook setup](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/api-notebooks)

## Build from source

### Local web preview

Use **Node.js 24 or later** and npm. Download `Research-Relay-source.zip`, then run the following from the directory containing the download.

```sh
unzip Research-Relay-source.zip
cd research-relay
npm run build
npm test
npm run dev
```

Open the preview at [http://127.0.0.1:4327/](http://127.0.0.1:4327/). It uses a loopback-only development identity and an in-memory SQLite database. Workspace changes in the preview reset when you restart it. Use `RELAY_PREVIEW_PORT=4330 npm run dev` to choose another port or `RELAY_PREVIEW_GUEST=1 npm run dev` to preview the guest experience.

Build before running the tests or dev server, since both load the generated Worker. The tests cover account-scoped records, chat matching, bookmark capture, model batches and handoffs, GitHub visibility changes, and Notebook Enterprise creation. External provider calls in these tests use fixtures.

### Build the macOS app

Install the Xcode Command Line Tools and run these commands in the extracted source directory. The desktop script packages the web build, compiles the Swift app, and checks the bundle’s ad hoc signature.

```sh
npm run build
bash scripts/build-desktop.sh "$PWD/Research Relay.app"
```

Open **Research Relay.app** after the build script reports a verified bundle.

### Source layout

The repository contains the two downloadable archives. The source archive expands into `research-relay/`.

| Path inside the source archive | Role |
| --- | --- |
| `ui/` | JavaScript dashboard, styles, icons, and installable web app assets. |
| `server/domain.mjs` | Shared workspace records, chat matching, and reading classification. |
| `server/index.mjs` and `server/providers.mjs` | Sites Worker, workspace API, MCP tools, and provider requests. |
| `desktop/` | Swift and WebKit app, local storage, and desktop menus. |
| `drizzle/0000_workspace.sql` | D1 schema for workspaces, credentials, and photos. |
| `scripts/` | Web and desktop builds, local preview, and verification suite. |
| `dist/web/` and `dist/server/index.js` | Generated web app files and Sites Worker. |

## Hosted deployment

Build the project and host `dist/server/index.js` as a Sites Worker. Bind a D1 database as `DB` and apply `drizzle/0000_workspace.sql` using the host’s migration workflow. Sites supplies the signed-in account identity. The Worker uses that identity to scope saved records, photos, and credentials.

| Setting | What to supply |
| --- | --- |
| `RELAY_ENCRYPTION_KEY` | A secret 32-byte key encoded in Base64. The Worker uses it to encrypt integration credentials. Keep the key stable across deployments to preserve access to existing connections. |
| `RELAY_STARTER` and `RELAY_OWNER_EMAIL` | Optional private starter JSON and the email for the account that should receive it on first sign-in. New workspaces begin empty by default. |
| `RELAY_SEED_CHATS` | Optional JSON array of starter conversation records for that account. The Worker also reads `RELAY_SEED_CHATS_2` through `RELAY_SEED_CHATS_4` for split imports. |

### MCP tools

The hosted Worker exposes MCP at `/mcp`. Workspace reads and changes use the signed-in account.

| Tool | What it does |
| --- | --- |
| `list_projects` | Lists projects and due dates. |
| `list_tasks` | Lists a project’s tasks, due dates, and priorities. |
| `add_task` | Adds a task to a project with an optional due date, priority, and notes. |
| `suggest_conversation_projects` | Suggests projects based on a conversation’s title and context. |
| `track_conversation` | Adds a conversation to a project or sends it to the Chat inbox for review. |

## Dashboard illustration

`ui/assets/topology.jpg` was created with built-in ImageGen for the overview.

> Use case: productivity-visual. Asset type: decorative background image in a compact research project dashboard banner. Generate a refined 3D render for mathematical research, wide landscape. A single fluid trefoil-knot ribbon made of translucent lilac and cool indigo glass, a precise fine surface mesh tracing its curved surface, viewed in three-quarter perspective, suspended at the far right. Subtle lighting with delicate diffraction, faint sparse graph lines near the lower right. Premium editorial design, crisp material. Pale periwinkle (#eeeaff) background with soft gradation, empty pale lavender on the left 58% for overlay text, minimal object at right about 32% of width. Keep the subject compact and fully in frame. No typography, no letters, no equations, no icons, no logos, no UI.
