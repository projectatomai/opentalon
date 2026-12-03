<p align="center">
  <img src="docs/screenshots/opentalon-app-icon.png" alt="OpenTalon app icon" width="148">
</p>

<h1 align="center">OpenTalon</h1>

<p align="center"><strong>A personal Kanban board for your tasks and your agents.</strong><br>Native apps for Mac, iPhone, and iPad.</p>

<p align="center">
  <a href="https://opentalon.ai/download"><strong>Download for Mac</strong></a> ·
  <a href="#connect-codex-and-claude-through-mcp">MCP setup</a> ·
  <a href="#send-a-task-to-an-agent">Send to agent</a> ·
  <a href="#build-the-mac-app">Build it yourself</a> ·
  <a href="LICENSE">public domain (Unlicense)</a>
</p>

---

Want to help build, test, or document the app? Read the [contribution guide](CONTRIBUTING.md).

## Language: Rust first

Rust is our programming language of choice across all of our products, this one included. New apps, features, tools, services and firmware are written in Rust. Web pages may use HTML, CSS and JavaScript where a browser needs them, with Rust compiled to WebAssembly where it fits. Do not start new work in Swift or any other platform-only language.

Status: This app is written in Swift today. It is a candidate to port to Rust. Keep the working Swift code running until the port is planned; don't rewrite it piecemeal.

## Plan your work on Mac

OpenTalon keeps your tasks, projects, notes, and attachments on your Mac. The board shows what’s ready to start, what you’ve handed off, and what’s done.

![OpenTalon for Mac showing the To do, Sent to agent, In progress, and Done columns](docs/screenshots/mac-board.webp)

## Connect Codex and Claude through MCP

OpenTalon’s local Model Context Protocol (MCP) connection lets an agent read and update your boards from its chat.

1. On Mac, open **Settings → Agent connection**, turn on **Enable MCP connection**, and click **Test connection**.
2. For **Claude Code**, click **Save project connection…** in OpenTalon. Open the same folder in Claude’s **Code** tab and approve the connection when prompted.
3. For **Codex**, add a **STDIO** server under **Settings → MCP servers**. Copy the fields shown in OpenTalon’s Codex setup, then save and reload the server.

> “List my OpenTalon projects and tell me which tasks are in progress.”

![The Agent connection section in OpenTalon for Mac with Enable MCP connection and Test connection](docs/screenshots/mac-mcp-connection.webp)

## Send a task to an agent

On Mac, move a card to **Sent to agent**. Choose Codex or Claude and select a model when options are available. OpenTalon starts a saved conversation in your configured working folder and moves the card to **In progress** when the agent picks it up.

On iPhone or iPad, open a task and tap **Send to agent**. Choose the agent and model, add an optional comment, and confirm. Your Mac starts the work after the request syncs.

Follow progress on the card. Add feedback or a screenshot to continue in the same conversation, and read the completion report in **Activity**. The Activity timeline records moves, edits, ordering, Archive/Trash actions and agent progress. **Comments** are reserved for messages you enter; agents write only to Activity. Earlier messages without reliable authorship remain preserved in Activity.

<table>
  <tr><th>Task Activity on iPad</th><th>Send to agent on iPhone</th></tr>
  <tr>
    <td align="center"><img src="docs/screenshots/ipad-task-activity.webp" alt="Task Activity on iPad with agent reports and an automatically recorded status change" width="420"></td>
    <td align="center"><img src="docs/screenshots/iphone-send-to-agent.webp" alt="Send to agent on iPhone with Codex and Claude choices, a model selector, and an optional comment" width="185"></td>
  </tr>
</table>

[Read the Send to agent guide](docs/SEND-TO-AGENT.md)

## Capture and follow up on iPhone and iPad

Capture a task on iPhone, then review the project on iPad. The companion syncs tasks, status updates, and queued agent handoffs with your Mac through your private iCloud database.

<table>
  <tr><th>Today on iPhone</th><th>Projects on iPad</th></tr>
  <tr>
    <td align="center"><img src="docs/screenshots/iphone-today.webp" alt="OpenTalon Today view on iPhone" width="230"></td>
    <td align="center"><img src="docs/screenshots/ipad-board.webp" alt="OpenTalon project on iPad showing tasks grouped by status" width="500"></td>
  </tr>
</table>

*Native app screenshots use sample tasks.*

## Keep a Markdown plan with the task

Add a plan when creating a task, or open **Plan** below Notes and Definition of Done. Read the preview, edit the Markdown source, and import or export a `.md` file. Plans travel with the task through project changes, Archive, Trash, restore and backups, and are included when you send work to an agent.

On supported Apple Intelligence devices, proofread a plan or describe a revision. Review the suggestion, choose **Apply to draft**, then **Save**. The saved document stays unchanged until you save; conflicting edits keep your draft for review.

<table>
  <tr><th>Markdown plan preview</th><th>Review an AI revision</th></tr>
  <tr>
    <td align="center"><img src="docs/screenshots/iphone-plan.webp" alt="A task plan preview with a checklist and code block" width="230"></td>
    <td align="center"><img src="docs/screenshots/iphone-plan-review.webp" alt="An AI plan suggestion with Discard and Apply to draft controls" width="230"></td>
  </tr>
</table>

The sparkle button on iPhone and iPad opens **Ask OpenTalon**. Find tasks, create work, change task fields, or propose a plan by chatting. Requests run through the app's existing controls; sending to an agent still opens the agent, model and comment dialog. Keep multiple local chats, start a new one, or delete individual chats or all history without deleting your tasks.

Apple Intelligence uses the on-device system model on supported hardware with OS version 26 or later. Manual plan editing also works without it. Mobile changes save locally and queue for the Mac through private iCloud sync; both apps must be updated for plans.

## Build the Mac app

On an Apple Silicon Mac with Xcode and ImageMagick, run these commands from the repository root.

```sh
OPENTALON_NATIVE_SIGNING=adhoc OPENTALON_NATIVE_OUTPUT="$PWD/.local-build" ./native/build.sh
open .local-build/OpenTalon.app
```

This builds the SwiftUI app and bundles the Node.js service used by the local SQLite store and MCP server. Set `OPENTALON_PROFILE` when running a development build against a separate test workspace.

## Build for iPhone and iPad

Open `native/ios/OpenTalonPhone.xcodeproj` in Xcode and run the **OpenTalonPhone** scheme. To test iCloud sync on hardware, configure the Mac and mobile builds with bundle identifiers and a CloudKit container under your own Apple Developer team.

## Run tests

Run `node --test native/runtime/*.test.cjs native/integration.test.cjs` with Node.js 25 or later. Run `swift test --package-path native/CompanionCore` for the shared Swift tests.

See the guide for [backing up your board](docs/BACKUPS.md). For help with the apps, visit [OpenTalon Support](https://opentalon.ai/help).

## Bugs and revision history

Tasks can be **Issue** or **Bug**. Bug labels appear on cards and details, and the type is included in the agent handoff. Creating a Bug does not send it to an agent automatically.

**View revision history** in task details shows saved changes to fields, project, status, order and the Markdown plan. Preview a revision before restoring it. A restore creates a new entry and retains newer history and current comments. It stops active agent work and reopens archived tasks; a saved Sent to agent status restores as To do. Restore a trashed task before restoring its fields. Existing tasks start with a migration baseline; edits made before this update cannot be reconstructed.

History is stored in the Mac's SQLite database and both full backup formats. Mobile syncs the newest revision and can request older pages from the Mac. Cached revisions remain readable offline; older pages and acknowledged restores require the Mac to be online. History is removed only when its task is permanently deleted or the workspace is replaced from a backup.


<table>
  <tr><th>A clearly labeled Bug</th><th>Saved task revisions</th></tr>
  <tr><td><img src="docs/screenshots/mobile-bug-task.webp" alt="Bug task details and quick actions on iPhone" width="340"></td><td><img src="docs/screenshots/mobile-task-history.webp" alt="Task revision history synced from Mac on iPhone" width="340"></td></tr>
</table>

## Open source, public domain (Unlicense)

OpenTalon is free, and its source is open under the [public domain (Unlicense)](LICENSE). Use it, change it, ship it, sell it. Third-party components keep their own licenses.

---

<p align="center"><strong>A <a href="https://projectatom.ai/">Project ATOM</a> app.</strong> Free, open source, and in the public domain (Unlicense).</p>

<p align="center">
  <a href="https://opentalon.ai">OpenTalon</a> ·
  <a href="https://inkspring.ai">Inkspring</a> ·
  <a href="https://jotley.ai">Jotley</a> ·
  <a href="https://glimmertoday.ai">Glimmer</a> ·
  <a href="https://pulsecanvas.ai">PulseCanvas</a> ·
  <a href="https://voxley.si">Voxley</a> ·
  <a href="https://textley.ai">Textley</a> ·
  <a href="https://graphley.ai">Graphley</a> ·
  <a href="https://bucksley.ai">Bucksley</a>
</p>

<p align="center"><a href="https://projectatom.ai/apps">Project ATOM apps</a> · <a href="https://projectatom.ai/apps#open-source">Open-source projects</a></p>
