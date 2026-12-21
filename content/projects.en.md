---
title: "Work"
description: "What I've built at work and on my own: a Go invoicing service, a mock server, an e-commerce module, a multi-tenant SaaS and my homelab."
date: 2025-01-01
draft: false
layout: "projects"
sitemap:
  priority: 0.8

# Schema of each projects[] entry:
#   context   company name or "Personal project"
#   period    free string ("2022 – 2024", "2024 – present"), may be empty
#   role      optional
#   title     case title
#   problem   one sentence on the problem (may be empty)
#   work      what I did
#   outcome   how it went (may be empty)
#   stack     list of strings
#   featured  true: also shown on the homepage
#   kind      "work" or "personal"
#   link, linkText  optional
#   status    optional ("ongoing")
projects:
  - context: "iliad Italia"
    period: "2024 – present"
    role: "Software Engineer"
    title: "Multi-tenant invoicing service in Go"
    problem: "Several internal services needed to issue electronic invoices, credit notes and debit notes through SDI, Italy's e-invoicing exchange: they needed one shared service, with a dashboard for the finance team."
    work: "Co-designed with the backend team: I defined the MVP scope and wrote the first lines of code. Today I'm one of the two active developers."
    outcome: "MVP completed in December 2026: invoices, credit and debit notes, PDFs and notifications to the services."
    stack: ["Go", "multi-tenant"]
    featured: true
    kind: "work"
    status: "ongoing"

  - context: "iliad Italia"
    period: "2024 – present"
    role: "Software Engineer"
    title: "Mock server for external services"
    problem: "Staging tests depended on the partners' development environments (billing, network line management)."
    work: "I rewrote the mock server: a Docker service that intercepts calls to partners and, when needed, acts as a proxy."
    outcome: "The backend team, the frontend and QA all use it. Staging tests no longer depend on the partners' environments."
    stack: ["Docker", "proxy"]
    featured: true
    kind: "work"

  - context: "Atik S.r.l."
    period: "2022 – 2024"
    role: "Web Developer"
    title: "Multichannel e-commerce module"
    problem: "Orders from Amazon, eBay, Shopify, PrestaShop and other channels were converted at runtime, and the orders view took about 2 minutes to load."
    work: "I rewrote the module from scratch, on my own: data is normalized at ingestion into a canonical JSON format shared by all platforms. I designed the SKU mapping between shops and ERP and the SKU-bundle handling, and wrote the PrestaShop connector installed on the customer's side."
    outcome: "The orders view now loads in under 5 seconds, down from about 2 minutes."
    stack: ["PHP", "Canonical JSON", "PrestaShop"]
    featured: true
    kind: "work"

  - context: "Personal project"
    period: "2026"
    title: "Transport SaaS"
    problem: "A B2B platform for transport companies: each customer manages fleet, drivers, warehouses and shipments in its own space, without seeing anyone else's data."
    work: "I isolated data on a shared database without third-party packages: automatic global scopes on models, a per-request tenant context, tenant impersonation for support, UUID identifiers and automated cross-tenant isolation tests."
    outcome: "Started out of boredom, it grew into an attempt at a product that never became one. I wrote up the architecture on the blog."
    stack: ["Laravel", "PostgreSQL", "Docker"]
    featured: true
    kind: "personal"
    link: "/en/article/saas-multi-tenant/saas-multi-tenant-laravel/"
    linkText: "How the isolation works"

  - context: "Personal project"
    period: ""
    title: "Mestolo"
    problem: "Recipes scattered across websites, screenshots and notes, a shopping list rewritten by hand every week, and no app I actually wanted to use: paid, full of ads, or keeping my data somewhere else."
    work: "An app for recipes, weekly meal plan, shopping list and pantry. It's a Docker image published on GHCR, with data in SQLite."
    outcome: "It runs in my homelab, reachable only from home and over Tailscale."
    stack: ["Python", "TypeScript", "Docker", "SQLite"]
    featured: false
    kind: "personal"
    link: "https://github.com/FrancescoCaglioti98/Mestolo"
    linkText: "Code on GitHub"

  - context: "Personal project"
    period: "2024 – present"
    role: "Maintainer"
    title: "Homelab"
    problem: ""
    work: "A MiniPC running ZimaOS where I experiment with self-hosting and personal services: access over Tailscale, Caddy reverse proxy with HTTPS, Immich for photos (only shared albums exposed to the Internet), monitoring with Grafana and VictoriaMetrics, nightly backups with restic and Backrest."
    outcome: "I've actually tested restoring the backups, not just taking them."
    stack: ["ZimaOS", "Docker", "Tailscale", "Caddy", "Grafana", "restic"]
    featured: false
    kind: "personal"
    status: "ongoing"
    link: "/en/uses/"
    linkText: "See the full stack"
---

Some things I've built, at work and on my own. For each one: the problem, what I did and how it went.
