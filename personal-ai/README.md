# Personal AI for Quantower project

**Optional desktop preview** · Organize simulated VWAP and liquidity display observations into a test log or a documentation note.

- **Document a VWAP display** — Capture display timing and missing test conditions.
- **Clarify liquidity labels** — Draft neutral descriptions for visual indicators.

This independent helper works with typed notes only. It has no terminal, market data, broker, account or order access. It is unaffiliated with the platform vendor.

## What you need

Sign in to an AI app you trust on your computer. It must support local Model Context Protocol (MCP) servers over standard input and output, keep the same process running between calls and let you open a loopback link. Use the browser on that computer. A browser-only chat, remote URL connector, phone app or remote development container alone cannot run this workflow.

The AI app manages sign-in and runs the model. This companion never asks for an AI password, session cookie or provider API key. Model access, eligibility, limits, billing and retention follow your provider, plan and organization settings. Use a dedicated conversation with unrelated tools and workspace access disabled. Your host may have other permissions beyond this companion.

## Connect once

Choose **one** method. Check that `chart_notes` is an unused name before adding it.

### Desktop extension

If you received a reviewed `chart-notes-personal-ai.mcpb` from a trusted source, open it in a desktop app that accepts local Node MCP bundles. Review the manifest, source and four tools before enabling it. A development bundle is unsigned. Follow your organization’s software policy. Do not disable security controls to install it.

### Source setup

Use Node.js 22.13 or later and npm. From the repository root on your computer, run

```sh
cd personal-ai
npm ci --ignore-scripts
node setup.mjs
```

The setup command **prints** configuration with absolute paths. It changes no settings. Keep the folder in place.

- **Codex CLI** — Sign in through Codex. If offered for your account, choose the ChatGPT sign-in option. Run the printed `codex mcp add` command, or merge the entry printed by `node setup.mjs --toml` into your Codex config. Use the indicated shell.
- **Claude Desktop** — Open the developer configuration in settings. Run `node setup.mjs --json` and merge just the named entry under `mcpServers`, preserving existing entries. Save and fully restart the app.
- **Other local MCP hosts** — Use the Node executable printed by setup and the absolute path to `server.mjs` as its only argument. No environment variables are required.

Start a new conversation. Ask the app to call `chart_notes_check`. It should list both tasks without opening a page. Then ask

> Call chart_notes_open_review and show me the local review link. Do not open it or enter any data for me.

## Review one draft

1. Open the entire returned `http://127.0.0.1` link, including the part after `#`, on the same computer within five minutes. Keep the original chat and tab open. Never forward the link.
2. Choose a task. Select **Try an example** or enter short notes. Select a passage and choose **Mark selection private** to hide it. You can also wrap it in `[PRIVATE]…[/PRIVATE]` or `[PRIVILEGED]…[/PRIVILEGED]`. The original clears when you share. Check the preview yourself. The tag and credential checks can miss sensitive material.
3. Use simulated display notes. Leave out balances, broker accounts, personal trades and proprietary strategy details. Tick the approval box and share. Changing the task or source resets approval.
4. Use **Copy prompt**. Paste it in the same conversation. It contains a private request ID and instructions. Approve only the matching read and draft tools. The AI app can read the approved preview and the task instructions using that ID.
5. Return to the review tab. Compare the draft against the approved text and edit it. Verify the display in a simulator. This draft provides no trading recommendation. Check the confirmation box to enable **Copy draft** or **Save text file**. Nothing is automatically applied.

### Try the first task

Enter only non-sensitive notes you are authorized to share. Try an example first. The first example for **Document a VWAP display** uses fictional notes.

> The VWAP line remained visible after noon on the test chart. The session time zone was not recorded. [PRIVATE]Test label[/PRIVATE]

Here’s an example of a draft you could review.

> Display note · The simulated VWAP line remained visible after noon. The session time zone was unspecified.
>
> Retest with the chart interval and session zone recorded.

Your model can return different wording. Check facts and omissions before using any draft.

## Privacy and recovery

- The connector reads its own installed files. It has no tool for reading other files or searching product data. It never calls a model or remote API. The signed-in host can send approved data to its provider, which may keep a copy.
- The local web page is served only on `127.0.0.1` while a review is active. One review is held in process memory. The page stores a random tab key in session storage for reloads. Original unshared notes and unsaved edits are lost on reload.
- The paired page has 15 minutes to prepare. Sharing starts a new 15-minute window for both the request and its draft. After a successful submission the request ID stops working. The local page can still display the draft until expiry.
- **Cancel request** prevents further reads or replies. **Discard and start over** clears the local draft. **Close review** also shuts down the local page server. These actions cannot recall text already read, copied, downloaded or retained in chat history.
- Lost the tab or restarted the host? Wait for expiry or restart the local connector, then request a fresh link. A link opens once. Use **Check for draft** if the tab was in the background. If a link is truncated, ask for the complete URL as plain text.
- To disconnect, close the review and remove the desktop extension or named server entry. For Codex CLI use `codex mcp remove chart_notes`. Restart the app. Removing this folder requires no product migration.

## Verification

From `personal-ai/` after a clean install, run

```sh
npm test
npm run bundle
```

The tests use a local SDK client with fictional text, including rejection, expiry, cancellation, duplicate delivery and archive checks. The unsigned bundle is written to `dist/`. Test its unpacked contents in a clean directory and review the license files before distribution. No model, provider sign-in, deployment or live account is needed for the automated checks.

| MCP tool                   | Authority                                                     |
| -------------------------- | ------------------------------------------------------------- |
| `chart_notes_check`        | List available tasks.                                         |
| `chart_notes_open_review`  | Open a temporary link for one review.                         |
| `chart_notes_get_request`  | Read the approved preview and instructions with a request ID. |
| `chart_notes_submit_draft` | Return one draft of up to 16,000 characters for review.       |
