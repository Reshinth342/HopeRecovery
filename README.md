![ HopeRecovery ](docs/banner.svg)

![HTML static](https://img.shields.io/badge/HTML-static-0b493f?style=flat-square) ![JavaScript vanilla](https://img.shields.io/badge/JavaScript-vanilla-0b493f?style=flat-square) ![Storage local](https://img.shields.io/badge/Storage-local-0b493f?style=flat-square)

# HopeRecovery

A static educational site with articles, a recovery journal and tools for noticing patterns in daily routines.

**[Explore HopeRecovery](https://reshinth342.github.io/HopeRecovery/)** · [Journal](https://reshinth342.github.io/HopeRecovery/tools/recovery-journal.html) · [Support directory](https://reshinth342.github.io/HopeRecovery/contact.html)

**[Watch the walkthrough](docs/demo.gif) · [Open site](https://reshinth342.github.io/HopeRecovery/) · [Full screenshot](docs/preview.jpg)**

## Walkthrough

Switch between light and dark themes, then open the journal to record a reflection. The example uses fictional entries. Export a copy before clearing browser data.

![Animated walkthrough of HopeRecovery](docs/demo.gif)

<details>
<summary>Desktop screenshot</summary>

![Desktop view of HopeRecovery](docs/preview.jpg)

</details>

## How it fits together

```mermaid
flowchart LR
  A[Home] --> B[Topic guides]
  A --> C[Journal and tracker] --> D[(Browser storage)]
  D --> E[JSON download]
```

## What you can do

| Tool | Purpose |
| --- | --- |
| Self-reflection | Work through prompts about habits and routines. |
| Trigger library | Explore situations and possible coping responses. |
| Craving tracker | Log intensity, context and actions. Review recent entries. |
| Recovery journal | Write a reflection and export your entries as JSON. |
| Support directory | Explore resources or download a personal draft as a text file. No messages are submitted. |

## Privacy and limits

This is an educational project. It does not diagnose conditions or provide clinical care. The site has no monitored inbox or emergency response service. Support resources vary by location.

Journal and craving entries use browser local storage. They are unencrypted and can be read by anyone with access to that browser profile or other scripts on the same origin. Avoid shared devices. Each tool has its own **Export entries** and **Clear saved entries** controls. Clearing data cannot be undone. Exported files remain on your device. The support page draft is separate and is not saved by the site.

## Run locally

```sh
git clone https://github.com/Reshinth342/HopeRecovery.git
cd HopeRecovery
python -m http.server 8080 --bind 127.0.0.1
```

Open [the homepage](http://127.0.0.1:8080/). Use sample entries to check saving, refreshing and exporting before trying the tools. No database or user account is required.

## Project layout

- `index.html` and `blog.html` provide navigation and articles.
- `tools/` contains the reflection and tracking screens.
- `js/app.js` handles navigation, search, local storage and downloads.
- `css/styles.css` defines the layout and themes.

For deployment, serve the static repository root over HTTPS. Use a dedicated origin when hosting personal-data tools alongside unrelated projects.
