# Obsidian Vault — Live VS Code Integration

A VS Code extension that turns any folder you open into a "live" Obsidian-aware
workspace: `[[wikilinks]]` become clickable, backlinks and tags show up in the
sidebar, and there's an interactive graph view — all reading/writing the exact
same `.md` files Obsidian uses, so edits in either app are instantly visible
in the other (they're the same files on disk, watched in real time).

---

## 1. Requirements

| Tool | Version | Why |
|---|---|---|
| Node.js | 18.x or 20.x LTS | build/compile the extension |
| npm | comes with Node | install dependencies |
| VS Code | 1.85+ | extension host API used |
| `yo` + `generator-code` (optional) | latest | only needed if you want to re-scaffold |
| `@vscode/vsce` | ^2.24 | packages the `.vsix` you install |
| An existing Obsidian vault | — | any folder with `.md` files (Obsidian itself isn't required to build/run this, only to double-check "live" behavior) |

Install the global scaffolding tool only if you plan to regenerate the skeleton:

```bash
npm install -g yo generator-code
```

Everything else is installed locally via `npm install` (see below) — you do **not**
need internet access at VS Code runtime, only at build time.

---

## 2. Project structure

```
obsidian-vscode/
├── package.json          # extension manifest: commands, views, settings
├── tsconfig.json
├── .vscode/
│   ├── launch.json        # F5 → Extension Development Host
│   └── tasks.json
├── .vscodeignore
├── src/
│   ├── extension.ts        # activation, command registration, wiring
│   ├── vaultIndex.ts        # parses vault, live file watcher, backlink graph
│   ├── linkProvider.ts       # go-to-definition / hover / autocomplete for [[links]]
│   ├── backlinksPanel.ts      # sidebar TreeViews: Backlinks + Tags
│   └── graphView.ts            # D3 force-directed graph webview
```

---

## 3. Install & run (development mode)

```bash
cd obsidian-vscode
npm install
npm run compile
```

Then in VS Code:

1. Open the `obsidian-vscode` folder.
2. Press **F5** (or Run → Start Debugging). This opens a new **Extension
   Development Host** window with the extension loaded.
3. In that new window, open your actual Obsidian vault folder
   (`File → Open Folder…`).
4. The extension activates automatically (`onStartupFinished`) and indexes
   every `.md` file in the vault.

If your vault isn't the open workspace folder, set the path explicitly in
`settings.json`:

```json
{
  "obsidianLive.vaultPath": "/absolute/path/to/MyVault"
}
```

---

## 4. Package it as a real, installable extension

```bash
npm install -g @vscode/vsce
vsce package
```

This produces `obsidian-vscode-live-0.1.0.vsix`. Install it into your normal
VS Code (not just the dev host) via:

```bash
code --install-extension obsidian-vscode-live-0.1.0.vsix
```

or Extensions panel → `...` menu → **Install from VSIX**.

---

## 5. What "live" means here

- **No conversion step.** The extension reads/writes the same `.md` files
  Obsidian uses — including the `.obsidian/` folder untouched — so there is
  nothing to sync or import.
- **File watcher** (`vscode.workspace.createFileSystemWatcher`) re-indexes a
  note the instant it changes on disk — whether the edit came from VS Code,
  Obsidian, git, or any other tool.
- Backlinks, the tag panel, and the graph view all subscribe to the index and
  redraw automatically when it changes.

## 6. Features implemented

- **Wikilink navigation** — `Ctrl/Cmd+Click` (Go to Definition) on
  `[[Note Name]]` jumps straight to that file.
- **Hover previews** — hovering a `[[link]]` shows the target note's title
  and tags without opening it.
- **Autocomplete** — typing `[[` suggests existing note names.
- **Backlinks panel** — Explorer sidebar view showing every note that links
  to the currently open note.
- **Tags panel** — every `#tag` and frontmatter `tags:` entry across the
  vault, expandable to the notes using it.
- **Graph view** — `Obsidian: Open Graph View` command opens a force-directed,
  zoomable/draggable graph (D3.js) of the whole vault; click a node to open
  that note.
- **Frontmatter-aware** — a small built-in YAML parser reads `title` and
  `tags` from frontmatter without needing a heavy YAML dependency.
- **Quick note creation** — `Obsidian: Create New Note` and
  `Obsidian: Open Today's Daily Note` commands.
- **Insert wikilink** — right-click in a note → "Insert Wikilink" → pick from
  a quick-pick list of every note in the vault.

## 7. Known simplifications (good "next steps" to mention in your writeup)

- The YAML frontmatter parser handles simple `key: value` and `key: [a, b]`
  pairs only — swap in the `gray-matter` npm package (already listed as a
  dependency) for full YAML support if your notes use nested frontmatter.
- Tag regex is a lightweight heuristic and doesn't special-case tags inside
  fenced code blocks.
- The graph view loads D3 from a CDN (`d3@7`) — for a fully offline build,
  vendor `d3.min.js` into `media/` and reference it as a local webview
  resource instead.
