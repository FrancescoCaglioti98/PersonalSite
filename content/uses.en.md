---
title: "Uses"
description: "The tools I write code with, and my homelab"
summary: "The tools Francesco Caglioti uses: PhpStorm, Neovim, kitty and Starship for code, and a homelab with ZimaOS, Tailscale, Caddy and Immich."
date: 2026-12-21
draft: false
layout: "uses"
sitemap:
  priority: 0.4
---

A page in the spirit of [uses.tech](https://uses.tech/): the tools I actually use every day, with a line on why. I update it when something changes.

## Editor and terminal

- **[PhpStorm](https://www.jetbrains.com/phpstorm/)** for PHP and Symfony projects. I still haven't found refactoring and code navigation this good on large codebases anywhere else, and I use it as my database client too.
- **[Neovim](https://neovim.io/)** with **[LazyVim](https://www.lazyvim.org/)** for everything else: Go, config files, markdown, quick edits. It starts instantly and keeps me in the terminal.
- **[kitty](https://sw.kovidgoyal.net/kitty/)** as my terminal, with the [Catppuccin Mocha](https://catppuccin.com/) theme and the CaskaydiaCove [Nerd Font](https://www.nerdfonts.com/).
- **[Starship](https://starship.rs/)** as my prompt, customised with the same Catppuccin palette: directory, git branch and status, project language, all on one line.
- **[tmux](https://github.com/tmux/tmux)** to keep several sessions open on the same project, especially over SSH.

## Development tools

- **git from the terminal**, with the **[GitHub CLI](https://cli.github.com/)** for pull requests and issues without opening the browser.
- **[fzf](https://github.com/junegunn/fzf)** and **[ripgrep](https://github.com/BurntSushi/ripgrep)** to find files and text in any repository, instantly.
- **[OrbStack](https://orbstack.dev/)** instead of Docker Desktop: lighter, and containers start right away.
- **[Bruno](https://www.usebruno.com/)** to try out APIs. Collections are plain text files, so they live in git next to the code.
- **[uv](https://docs.astral.sh/uv/)** for Python scripts, without managing virtualenvs by hand.
- **[Claude Code](https://github.com/anthropics/claude-code)** and the **[Claude](https://claude.ai/)** app: to think a problem through, review code and automate the boring parts.
- **[Raycast](https://www.raycast.com/)** as my launcher, **[Obsidian](https://obsidian.md/)** for notes, **[Bitwarden](https://bitwarden.com/)** for passwords and **[Chrome](https://www.google.com/chrome/)** as my browser.

## Homelab

A mini PC at home where I try out what I can't try at work. How I reach it from outside is in the [Tailscale article](/en/article/tailscale/).

- **NiPoGi E2 mini PC** with an Intel N97, 16 GB of RAM and a 512 GB SSD: low power, and more than enough for my services.
- **[ZimaOS](https://github.com/IceWhaleTech/ZimaOS)** as the OS: every service is a Docker Compose app, easy to install and to restore.
- **[Tailscale](https://tailscale.com/)** to reach my services away from home without opening ports on the router.
- **[Caddy](https://caddyserver.com/)** as reverse proxy, with a wildcard certificate obtained through Cloudflare DNS: every service gets its own name and HTTPS, even though it's only reachable from my home network and Tailscale.
- **[Immich](https://immich.app/)** for photos, with **[Immich Public Proxy](https://github.com/alangrainger/immich-public-proxy)** as the only thing exposed to the Internet: it only shows the albums I share.
- **[BookOrbit](https://github.com/bookorbit/bookorbit)** for ebooks, PDFs and comics.
- **[Mestolo](https://github.com/FrancescoCaglioti98/Mestolo)**, a project of mine: recipes, weekly meal plan, shopping list and pantry.
- **[Grafana](https://grafana.com/)** with **[VictoriaMetrics](https://victoriametrics.com/)** for monitoring, with alerts on Telegram and by email.
- **[restic](https://restic.net/)** with **[Backrest](https://github.com/garethgeorge/backrest)** for nightly backups, plus a copy on a USB drive. I've actually tested the restore, not just the backup.
