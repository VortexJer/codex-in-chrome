<p align="center"><img src="docs/logo.svg" width="112" alt=""></p>
<h1 align="center">Codex in Chrome</h1>
<p align="center">Let Codex work in your real Chrome, in its own tab group, with you holding the switch.</p>
<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="#you-hold-the-switch">You hold the switch</a> ·
  <a href="#what-codex-can-do">Tools</a> ·
  <a href="docs/reference.md">Reference</a>
</p>

<p align="center"><img src="docs/cover.webp" alt="A browser window with an orange pointer, filling in floating forms"></p>

A Chrome extension and a small local server that give Codex a browser: your own, with the sites where you are already signed in. It opens pages, fills in forms, reads, takes screenshots and looks at the console.

<p align="center"><img src="docs/img/banner.png" width="860" alt="Codex filling in a delivery form, with the permission panel next to it"></p>

- **It stays in its corner.** Codex works in its own tab group. Your other tabs are out of its reach unless you hand one over.
- **It reads little.** Pages arrive as a compact outline, and after each action only what changed. Screenshots only when asked for.
- **Nothing in the middle.** Everything runs on your computer, with no API key and no extra model.

## Install

You need Windows, Node.js 20 or later, Chrome, and a Codex client that supports local MCP servers.

1. Clone or download this repository into a folder you will not move.
2. Run `install.cmd`.
3. In `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose the `extension` folder.
4. Open the extension's panel and click **Save authorization**.
5. Restart Codex and ask it to open a page.

The installer touches only this connector's entry in your Codex configuration, after backing it up, and adds a skill. [Options and details](docs/reference.md).

## You hold the switch

Nothing works until you save an authorization. The panel proposes the broadest one, so narrow it if you prefer:

| | Proposed | You can choose |
|---|---|---|
| What it can do | Read, navigate and interact | Read only |
| Where | All websites | Only the sites you list |
| For how long | Until you revoke it | A set time, or this Chrome session |

**Pause** stops it for a while. **Stop and revoke** cuts access until you authorize it again.

The server listens only on your own computer. Any program running there counts as trusted.

## What Codex can do

| Tool | |
|---|---|
| `go` | Open a page, go back, reload |
| `snap` | See the page as an outline with a reference for each element |
| `do` | Click, type, choose, scroll, wait and upload, several steps at once |
| `read` | Read the text of a page |
| `shot` | Take a screenshot |
| `tabs` | Manage its tabs |
| `js`, `log` | Run JavaScript and look at the console and network |

## Update and uninstall

To update, pull the changes, run `install.cmd` again, reload the extension and restart Codex.

To remove it, click **Stop and revoke**, run `uninstall.cmd` and remove the extension from `chrome://extensions`.

## More

[Reference](docs/reference.md) · [What was tested in this release](docs/VALIDATION.md) · [Changelog](CHANGELOG.md)

## License

MIT. Independent project, not affiliated with OpenAI or Google.
