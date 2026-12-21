---
title: "Lavoro"
description: "Cosa ho costruito al lavoro e per conto mio: un servizio di fatturazione in Go, un mock server, un modulo e-commerce, un SaaS multi-tenant e l'homelab."
date: 2025-01-01
draft: false
layout: "projects"
sitemap:
  priority: 0.8

# Schema di ogni voce di projects[]:
#   context   azienda oppure "Progetto personale"
#   period    stringa libera ("2022 – 2024", "2024 – oggi"), può essere vuota
#   role      facoltativo
#   title     titolo del caso
#   problem   una frase sul problema (può essere vuota)
#   work      cosa ho fatto
#   outcome   come è andata (può essere vuoto)
#   stack     lista di stringhe
#   featured  true: compare anche in homepage
#   kind      "work" oppure "personal"
#   link, linkText  facoltativi
#   status    facoltativo ("in corso")
projects:
  - context: "iliad Italia"
    period: "2024 – oggi"
    role: "Software Engineer"
    title: "Servizio di fatturazione multi-tenant in Go"
    problem: "Più servizi interni dovevano emettere fatture, note di credito e note di debito elettroniche verso lo SDI: serviva un unico servizio condiviso, con un pannello per il team finance."
    work: "Co-progettato con il team backend: ho definito il perimetro dell'MVP e scritto le prime righe di codice. Oggi sono uno dei due sviluppatori attivi."
    outcome: "MVP completato a dicembre 2026: fatture, note di credito e di debito, PDF e notifiche ai servizi."
    stack: ["Go", "multi-tenant"]
    featured: true
    kind: "work"
    status: "in corso"

  - context: "iliad Italia"
    period: "2024 – oggi"
    role: "Software Engineer"
    title: "Mock server dei servizi esterni"
    problem: "I test in staging dipendevano dagli ambienti di sviluppo dei partner (billing, gestione linee di rete)."
    work: "Ho riscritto il mock server: un servizio Docker che intercetta le chiamate ai partner e, all'occorrenza, fa da proxy."
    outcome: "Lo usano il team backend, il frontend e il QA. I test in staging non dipendono più dagli ambienti dei partner."
    stack: ["Docker", "proxy"]
    featured: true
    kind: "work"

  - context: "Atik S.r.l."
    period: "2022 – 2024"
    role: "Web Developer"
    title: "Modulo e-commerce multicanale"
    problem: "Gli ordini di Amazon, eBay, Shopify, PrestaShop e altri canali venivano convertiti a runtime, e la vista ordini impiegava circa 2 minuti a caricarsi."
    work: "Ho riscritto il modulo da zero, in autonomia: i dati vengono normalizzati in fase di ingestione verso un JSON canonico comune a tutte le piattaforme. Ho progettato la transcodifica degli SKU tra shop ed ERP e la gestione degli SKU-bundle, e scritto il connettore PrestaShop installato lato cliente."
    outcome: "La vista ordini si carica da circa 2 minuti a meno di 5 secondi."
    stack: ["PHP", "JSON canonico", "PrestaShop"]
    featured: true
    kind: "work"

  - context: "Progetto personale"
    period: "2026"
    title: "SaaS Trasporti"
    problem: "Una piattaforma B2B per aziende di trasporti: ogni cliente gestisce flotta, autisti, magazzini e trasporti nel proprio spazio, senza vedere i dati degli altri."
    work: "Ho isolato i dati su un database condiviso, senza package esterni: global scope automatico sui model, contesto tenant per singola richiesta, impersonificazione dei tenant per il supporto, UUID come identificatori e test automatici di isolamento cross-tenant."
    outcome: "Nato per noia, è cresciuto in un tentativo di prodotto che non è mai diventato tale. L'architettura l'ho raccontata sul blog."
    stack: ["Laravel", "PostgreSQL", "Docker"]
    featured: true
    kind: "personal"
    link: "/article/saas-multi-tenant/saas-multi-tenant-laravel/"
    linkText: "Come funziona l'isolamento"

  - context: "Progetto personale"
    period: ""
    title: "Mestolo"
    problem: "Ricette sparse tra siti, screenshot e note, lista della spesa rifatta a mano ogni settimana, e nessuna app che volessi davvero usare: a pagamento, piene di pubblicità o con i miei dati altrove."
    work: "Un'app per ricette, piano settimanale dei pasti, lista della spesa e dispensa. È un'immagine Docker pubblicata su GHCR, con i dati in SQLite."
    outcome: "Gira nel mio homelab, raggiungibile solo da casa e via Tailscale."
    stack: ["Python", "TypeScript", "Docker", "SQLite"]
    featured: false
    kind: "personal"
    link: "https://github.com/FrancescoCaglioti98/Mestolo"
    linkText: "Il codice su GitHub"

  - context: "Progetto personale"
    period: "2024 – oggi"
    role: "Maintainer"
    title: "Homelab"
    problem: ""
    work: "Un MiniPC con ZimaOS dove sperimento con self-hosting e servizi personali: accesso con Tailscale, reverse proxy Caddy con HTTPS, Immich per le foto (esposti su Internet solo gli album condivisi), monitoraggio con Grafana e VictoriaMetrics, backup notturno con restic e Backrest."
    outcome: "Il ripristino dei backup l'ho provato davvero, non solo il backup."
    stack: ["ZimaOS", "Docker", "Tailscale", "Caddy", "Grafana", "restic"]
    featured: false
    kind: "personal"
    status: "in corso"
    link: "/uses/"
    linkText: "Vedi lo stack completo"
---

Alcune cose che ho costruito, al lavoro e per conto mio. Per ognuna: il problema, cosa ho fatto e com'è andata.
