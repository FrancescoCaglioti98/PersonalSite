---
title: "Uses"
description: "Gli strumenti che uso per scrivere codice e il mio homelab"
summary: "Gli strumenti di Francesco Caglioti: PhpStorm, Neovim, kitty e Starship per il codice, e un homelab con ZimaOS, Tailscale, Caddy e Immich."
date: 2026-12-21
draft: false
layout: "uses"
sitemap:
  priority: 0.4
---

Una pagina sullo stile di [uses.tech](https://uses.tech/): gli strumenti che uso davvero ogni giorno, con una riga sul perché. La aggiorno quando cambia qualcosa.

## Editor e terminale

- **[PhpStorm](https://www.jetbrains.com/phpstorm/)** per i progetti PHP e Symfony. Il refactoring e la navigazione del codice su progetti grandi non li ho ancora trovati altrove, e lo uso anche come client per i database.
- **[Neovim](https://neovim.io/)** con **[LazyVim](https://www.lazyvim.org/)** per tutto il resto: Go, configurazioni, markdown, file al volo. Parte in un attimo e non mi fa uscire dal terminale.
- **[kitty](https://sw.kovidgoyal.net/kitty/)** come terminale, con il tema [Catppuccin Mocha](https://catppuccin.com/) e il font CaskaydiaCove [Nerd Font](https://www.nerdfonts.com/).
- **[Starship](https://starship.rs/)** come prompt, personalizzato con la stessa palette Catppuccin: directory, branch e stato di git, linguaggio del progetto, tutto in una riga.
- **[tmux](https://github.com/tmux/tmux)** per tenere aperte più sessioni sullo stesso progetto, soprattutto quando sono collegato in SSH.

## Strumenti di sviluppo

- **git da terminale**, con la **[GitHub CLI](https://cli.github.com/)** per pull request e issue senza aprire il browser.
- **[fzf](https://github.com/junegunn/fzf)** e **[ripgrep](https://github.com/BurntSushi/ripgrep)** per trovare file e testo in qualunque repository, in un attimo.
- **[OrbStack](https://orbstack.dev/)** al posto di Docker Desktop: più leggero, e i container partono subito.
- **[Bruno](https://www.usebruno.com/)** per provare le API. Le collezioni sono file di testo, quindi finiscono in git insieme al codice.
- **[uv](https://docs.astral.sh/uv/)** per gli script Python, senza dover gestire virtualenv a mano.
- **[Claude Code](https://github.com/anthropics/claude-code)** e l'app di **[Claude](https://claude.ai/)**: per ragionare su un problema, rivedere codice e automatizzare le parti noiose.
- **[Raycast](https://www.raycast.com/)** come launcher, **[Obsidian](https://obsidian.md/)** per gli appunti, **[Bitwarden](https://bitwarden.com/)** per le password e **[Chrome](https://www.google.com/chrome/)** come browser.

## Homelab

Un MiniPC in casa su cui provo quello che non posso provare al lavoro. Come ci accedo da fuori l'ho raccontato nell'[articolo su Tailscale](/article/tailscale/).

- **MiniPC NiPoGi E2** con Intel N97, 16 GB di RAM e SSD da 512 GB: consuma poco e per i miei servizi basta e avanza.
- **[ZimaOS](https://github.com/IceWhaleTech/ZimaOS)** come sistema: ogni servizio è un'app Docker Compose, facile da installare e da ripristinare.
- **[Tailscale](https://tailscale.com/)** per raggiungere i servizi da fuori casa senza aprire porte sul router.
- **[Caddy](https://caddyserver.com/)** come reverse proxy, con un certificato wildcard ottenuto via DNS di Cloudflare: ogni servizio ha il suo nome e HTTPS, anche se è raggiungibile solo dalla rete di casa e da Tailscale.
- **[Immich](https://immich.app/)** per le foto, con **[Immich Public Proxy](https://github.com/alangrainger/immich-public-proxy)** come unica cosa esposta su Internet: mostra solo gli album che condivido.
- **[BookOrbit](https://github.com/bookorbit/bookorbit)** per ebook, PDF e fumetti.
- **[Mestolo](https://github.com/FrancescoCaglioti98/Mestolo)**, un progetto mio: ricette, piano settimanale dei pasti, lista della spesa e dispensa.
- **[Grafana](https://grafana.com/)** con **[VictoriaMetrics](https://victoriametrics.com/)** per il monitoraggio, con gli alert su Telegram e per mail.
- **[restic](https://restic.net/)** con **[Backrest](https://github.com/garethgeorge/backrest)** per il backup notturno, più una copia su un disco USB. Il ripristino l'ho provato davvero, non solo il backup.
