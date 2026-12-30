<div style="text-align: center; padding: 0 0 15px;">
  <div style="font-size: 76px; font-family: Georgia, 'Times New Roman', serif; color: var(--b3-theme-on-background); letter-spacing: 3px; line-height: 1; margin-bottom: 22px;">Lumina</div>
  <div style="color: var(--b3-theme-on-surface); font-size: 15px; letter-spacing: 0.3px; margin-bottom: 10px;">A new way to instantly capture every fleeting thought.</div>
  <div style="color: var(--b3-theme-on-surface-light); font-size: 13px; letter-spacing: 0.2em; text-transform: uppercase;">If you like writing things down, start right now.</div>

  <div style="display: flex; gap: 10px; align-items: center; justify-content: center; flex-wrap: wrap; margin-top: 16px;">
    <a href="https://ld246.com/article/1778921929846" target="_blank" rel="noopener noreferrer"
        style="display: inline-flex; align-items: center; gap: 5px; padding: 6px 14px; background: linear-gradient(135deg, #2d8cf0 0%, #5cadff 100%); color: white; border-radius: 6px; text-decoration: none; font-size: 13px; font-weight: 500;">
        📖 Guide (Chinese)
    </a>
    <a href="https://ld246.com/article/1777266791604" target="_blank" rel="noopener noreferrer"
        style="display: inline-flex; align-items: center; gap: 5px; padding: 6px 14px; background: linear-gradient(135deg, #ff9900 0%, #ffb84d 100%); color: white; border-radius: 6px; text-decoration: none; font-size: 13px; font-weight: 500;">
        💬 Feedback
    </a>
  </div>
</div>

## What is Lumina

Lumina (轻语) is a note-taking plugin for [SiYuan](https://b3log.org/siyuan) built around one idea: writing something down should take one second. It opens as a normal side panel on desktop and as a full-screen, mobile-first view on phones.

Everything is stored inside the plugin's own data files, so notes never pollute your document tree unless you ask for it — syncing into a daily note is one switch away.

## Features

- **Notes (Breeze)** — a Flomo-style timeline: type, press Enter, done. Tags, images, links, task lists, pinning, archiving, search and date filters.
- **Moments** — a social-feed style journal with cover image, mood, weather, category and location, plus comments. Optional passcode lock.
- **Gallery** — a masonry view of all images used in notes and moments.
- **Table & Stats** — edit notes as a table; heatmap, tag cloud, writing rhythm and streaks.
- **LifeLog** — time-block logging that turns records into a timeline with durations and weekly stats.
- **Trips** — a canvas for planning a trip: days, stops, links and colors.
- **Sync to documents** — optionally write notes or moments into daily notes or a fixed document, using a customizable template with `{{date}}`, `{{content}}` and other placeholders.
- **Export / import** — export to Markdown, Word or image; import data from earlier Lumina releases.

## Install

1. Open SiYuan → **Settings → Marketplace → Downloaded**, search for `Lumina` and install it.
2. Enable the plugin, then click the Lumina icon in the dock (or the top bar) to open it.

Manual install: put this folder under `data/plugins/siyuan-lumina/` in your workspace and reload SiYuan.

> Requires SiYuan 3.3.3 or later.

## Quick start

- **Write a note** — open **Notes**, type in the box at the bottom and press Enter. Typing `#tag` inside the text creates tags on the fly.
- **Switch views** — the bottom tab bar (mobile) or the left icon rail (desktop) moves between Notes, Gallery, Stats, Moments, LifeLog and Trips.
- **Find things again** — use the search box, or click the arrow next to “All notes” for quick filters (no tag, has comments / images / links / tasks, archived).
- **Make it yours** — Settings covers layout, font size, image sizes, which toolbar buttons to show, and where the sidebar appears.
- **Sync into your notes** — enable **Settings → Data sync**, choose a daily-note notebook or a fixed document, then run **Batch sync** to write existing entries.

## Language support

The interface follows the language you set in SiYuan — currently Simplified Chinese and English. Anything not translated yet falls back to Chinese rather than showing a raw key, so switching languages never leaves the UI half-broken.

Want another language? Contributions are welcome.

## Data

Plugin data is kept under the plugin's own storage (`lumina-records`, `lumina-moments`, `lumina-travel`, `lumina-settings`). Uninstalling the plugin keeps your notes and moments; only the settings file is removed.

## Use with AI (MCP)

SiYuan 3.8.0 and later ship a built-in MCP server, so an AI client can read your Lumina notes and add new ones through a small inbox file. No extra MCP server needs to be installed.

Full guide (client setup, reading, writing, troubleshooting): **[docs/mcp.md](https://github.com/LunaNorth/siyuan-lumina/blob/main/docs/mcp.md)** · [中文](https://github.com/LunaNorth/siyuan-lumina/blob/main/docs/mcp.zh-CN.md)

## Feedback

- Bugs, ideas and translation fixes: [community thread](https://ld246.com/article/1777266791604) or [open an issue](https://github.com/LunaNorth/siyuan-lumina/issues).
- When reporting a problem, please include: SiYuan version, plugin version, which view you were in, the steps to reproduce, and anything printed in the developer console (`Ctrl/Cmd + Shift + I`).
- The in-app guide is Chinese-only for now; English documentation is being added gradually. Ask in the thread and I will reply in English.

## Changelog

### v2.6.3
- **Fix** — Switching back from Time Book to All Notes left the list half-height with blank space below.
- **Improved** — Images and files in the Breeze editor are now uploaded only on send/save; add or remove them freely before posting.
- **New** — Drag images, videos or files straight into the Breeze editor.

### v2.6.2
- **Fix** — Some Chinese UI locales (Traditional Chinese, legacy `zh_CN`) turned English after updating.
- **Fix** — Book settings showed a Chinese label in the English UI.

### v2.6.1
- **New** — The Time Book table of contents is grouped by month and can be collapsed, with indented entries for clearer hierarchy.
- **Improved** — On desktop the book header and cover card stay pinned; only the table of contents scrolls, without a visible scrollbar.
- **Improved** — Book cards now match Breeze note cards in radius, background and border, with lighter shadows and theme-aware paper color.
- **Fix** — Removed the duplicate tag row under each reader page.

<details>
<summary>Past updates</summary>

### v2.6.0
- **Fix** — Images and videos uploaded on Android showed no thumbnail: videos were a black block and images were blank, both in the attachment bar and in note cards.
- **Fix** — When a file can't be rendered (HEIC photos, some video codecs), the thumbnail now shows its file type instead of an empty box.
- **Fix** — On older Android WebViews, image and video grids collapsed to zero height and were invisible.
- **Improved** — The video viewer now plays from a clean URL instead of starting at 0.1s.

### v2.5.9
- **Fix** — In the browser version, Enter in the Breeze sidebar posted a note by accident. It now inserts a newline unless "Enter to submit" is on, and list continuation no longer submits.
- **Fix** — Long non-Chinese text in Moments (e.g. Vietnamese) could overflow the card sideways; it now breaks by character.
- **Improved** — The "Enter to submit" setting description now covers both the main input and the sidebar.

### v2.5.8
- **New** — Moments now has an Album tab: browse every post by date, with filters for type, location, mood and category.
- **New** — Quick Note window: press `⌥⌘U` to capture a thought anywhere, then save it straight into Breeze.
- **Fix** — Quick Note save and upload failed with an empty error; images are now previewed locally and only uploaded when you hit Save.
- **Improved** — Cancel now discards the note instead of saving it, and saving closes the window.

### v2.5.7
- **New** — works with AI: SiYuan 3.8+ ships an MCP server, so an AI client can read your Lumina notes and add new ones through an inbox file (Settings → Data sync → AI / MCP).
- **Note** — there is no extra MCP server to install; see [docs/mcp.md](https://github.com/LunaNorth/siyuan-lumina/blob/main/docs/mcp.md) for setup.

### v2.5.6
- **Fix** — in LifeLog, tapping Save spun and then went back to normal without saving anything. Most likely when the notebook has no daily-note path set, or after settings were reset on a new device.
- **Fix** — a failed save now tells you why, instead of doing nothing at all.
- **Improved** — LifeLog saving is more forgiving: a record still goes through when the daily-note settings are incomplete.

### v2.5.5
- **Fix** — Flomo sign-in stopped working after Flomo changed its login endpoint. Sign-in and sync are back.
- **Fix** — editing a LifeLog record made it disappear from the timeline.
- **Improved** — Flomo notes now sync into Breeze by default instead of the daily note.

### v2.5.4
- **Fix** — on mobile, the plugin's dock entry disappeared after being opened once; the drawer's entry bar is no longer hidden.
- **New** — multilingual interface: follows SiYuan's UI language across settings, views, toolbars, dates and notifications.

Older entries and the full history are in the [Chinese README](README.zh-CN.md).

</details>
