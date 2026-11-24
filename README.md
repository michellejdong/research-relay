# Research Relay

Research Relay is a desktop and web dashboard for research projects, AI conversations, and project records.

## Use the workspace

Open [Research Relay](https://research-relay-workspace.crafty-boot-5238.chatgpt.site) and sign in. Use **Install desktop app** for a standalone window that shares the signed-in web workspace. There is also a self-contained macOS app for local project records. Its data is stored on the Mac and can be exported from Settings.

- **Projects and Tasks** keep urgency, deadlines, completion, work sessions, and next steps together.
- **AI conversations** tracks linked chats and runs started in the dashboard. **Handoffs** supports manual copy, approval, or automatic delivery to a connected API. **AI usage** records dashboard runs and provider-reported usage and accepts manual entries.
- **Meetings** stores notes, action items, and photos. **Read later** captures papers, posts, and forms with suggested categories and topic labels, review status, and urgency. Install **Quick capture** from the browser to save a page with a bookmarklet. **Email follow-ups** stores drafts, reply status, due dates, and links to the original email.
- **Integrations** connects OpenAI, Claude, Gemini, and Perplexity with each user's provider API key. Codex, ChatGPT chat links, Muse, NotebookLM, and other AI services can be attached by link. Links use manually maintained conversation state.
- **GitHub** uses a token with repository administration and contents permissions. When automatic repository creation is enabled, new repositories are private. A separate action confirms a change to public.
- **Overleaf** links a project editor and supports a LaTeX workflow through GitHub. Commit a `main.tex` file if needed, then import the repository in Overleaf. Pull and push in Overleaf under **Integrations → GitHub** with an eligible plan.
- **Settings** exports project records as JSON. Meeting image files are stored with the workspace separately from the JSON export.

## Build from source

Requirements for local web development are Node.js 24 and npm. Unzip the source and open its root directory.

```sh
npm run build
npm test
npm run dev
```

The local preview is available at `http://127.0.0.1:4327/` and uses in-memory SQLite. The harness supplies a loopback-only development identity. Its data resets when restarted.

Build the standalone app with Apple command-line tools on macOS.

```sh
scripts/build-desktop.sh "/absolute/path/Research Relay.app"
```

Host `dist/server/index.js` as a Sites Worker with a D1 binding named `DB`. Apply `drizzle/0000_workspace.sql` using the host's migration workflow. Sites provides the signed-in identity headers. Set `RELAY_ENCRYPTION_KEY` to a secret 32-byte Base64 key for per-user integration credentials. Keep the same key across builds. The optional private `RELAY_STARTER` and `RELAY_SEED_CHATS` settings populate the owner workspace on first sign-in. Without them, each account starts empty.

The Sites MCP interface supports listing projects and tasks, adding tasks with due dates, and tracking conversations. It requires the signed-in workspace identity for data and mutations.

## Dashboard illustration

`ui/assets/topology.jpg` was created with built-in ImageGen for the overview.

> Use case: productivity-visual. Asset type: decorative background image in a compact research project dashboard banner. Generate a refined 3D render for mathematical research, wide landscape. A single fluid trefoil-knot ribbon made of translucent lilac and cool indigo glass, a precise fine surface mesh tracing its curved surface, viewed in three-quarter perspective, suspended at the far right. Subtle lighting with delicate diffraction, faint sparse graph lines near the lower right. Premium editorial design, crisp material. Pale periwinkle (#eeeaff) background with soft gradation, empty pale lavender on the left 58% for overlay text, minimal object at right about 32% of width. Keep the subject compact and fully in frame. No typography, no letters, no equations, no icons, no logos, no UI.
