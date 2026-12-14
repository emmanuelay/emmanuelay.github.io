---
date: 2026-12-14
author: Emmanuel Ay
draft: false
title: A wiki for any folder of markdown
tags: ["go","markdown","tools"]
---

I started [zwiki](https://github.com/emmanuelay/zwiki) back in 2023 as a small Zettelkasten experiment, then left it alone for a long time. This fall I picked it up again and rebuilt most of it. It's now the tool I wanted from the start: point it at any folder of markdown and get a wiki in the browser.

<!--more-->

```sh
zwiki ~/notes
```

That's it. Project docs, architecture decision records, a notes vault — whatever the folder holds, you can browse, search and edit it on `localhost:1337`. The files stay plain markdown on disk, so you can keep editing them in your editor or with git, and zwiki picks up the changes as they happen.

The features I use the most:

- **Links that don't break.** Type `[[` in the editor to pick a note, and zwiki writes a normal relative markdown link, so it works on GitHub too. Rename or move a note or a folder, and the links pointing to it are rewritten.
- **Backlinks.** Every note shows which notes link to it. This is the Zettelkasten part, and it's what makes a pile of files feel connected.
- **Search** with `⌘K`, with tags from frontmatter as filters.
- **Mermaid diagrams**, rendered on the server in Go.
- **Static export**, for when you want to publish the docs as a plain HTML site.

It's a single Go binary with the UI embedded. No CDNs, no build step, works offline. Since it edits your files, it's also careful about it: it only listens on localhost, all file access is locked to the wiki folder, and saves are atomic. If a file changed on disk since you opened it, you get a warning instead of an overwrite.

Install it with Homebrew:

```sh
brew trust emmanuelay/tap
brew install emmanuelay/tap/zwiki
```

Binaries for macOS, Linux and Windows are on the [releases page](https://github.com/emmanuelay/zwiki/releases). The project is open source and available on [GitHub](https://github.com/emmanuelay/zwiki).
