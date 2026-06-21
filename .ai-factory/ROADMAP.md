# Project Roadmap

> Albion Online reference hub (RU/EN) — items, patches, Avalon Roads, build generator, and killboard powered by Laravel + Vue 3 + Inertia.

## Milestones

- [ ] **Infrastructure Bootstrap** — deploy Laravel + Inertia + MoonShine on European VPS, configure Redis, Meilisearch, Cloudflare CDN, and locale scaffolding
- [ ] **Items Data Pipeline** — parse `ao-bin-dumps` XML/JSON, seed `items`, `item_translations`, `item_categories`, `item_stats` tables with RU/EN localization
- [ ] **Skills Data Pipeline** — import `skills`, `skill_translations`, `skill_values` from bin-dumps and link skills to items
- [ ] **Patch Diff Automation** — build version-comparison script that generates `patches` + `balance_changes` records (before/after values) from consecutive dump snapshots
- [ ] **Avalon Roads Catalog** — populate `locations` + `location_aliases`, configure Meilisearch facets (`zone_color`, `tier`, `quality_level`, `has_hideout`, `is_deep`)
- [ ] **Global Search UI** — fuzzy search bar with `/` hotkey, arrow-key navigation, Enter-to-navigate, entity priority ranking (items → locations → skills → builds)
- [ ] **Items UI** — `/items` listing with tier/category/tag filters and `/items/{slug}` detail page showing stats, related skills, and balance change tabs
- [ ] **Roads UI** — `/roads` zone finder with alias + initialism regex matching (`ard rav` → `Ard-Ravensburg`) and one-click clipboard copy
- [ ] **Build Generator** — `/builds/create` interactive 8-slot character doll with skill/passive selection, DB persistence, shareable link generation, and PNG/JPG canvas export
- [ ] **Killboard Prototype** — Gameinfo API ingestion via queued jobs with backoff, raw JSON storage, and parsed `players`, `guilds`, `alliances`, `kill_events` tables
- [ ] **Admin Panel** — MoonShine resources for manual localization, patch context annotation (buff/nerf/rework labels, comments), and queue monitoring
- [ ] **Performance & SEO** — server-side rendering or SSR-compatible meta tags, sub-50ms search response validation, image CDN via render.albiononline.com proxy
- [ ] **Production Hardening** — rate limiting, API backoff enforcement, error tracking, automated DB backups, and staging → production deploy pipeline

## Completed

| Milestone | Date |
|-----------|------|