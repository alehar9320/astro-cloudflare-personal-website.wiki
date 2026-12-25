# Taste Log

**Owner:** Sage · Dated quiet / material notes. Canonical rings: [Taste Radar](Taste-Radar).

## Exec summary

Latest: **2026-12-25 quiet** (delivery gap from 21 Dec persists; no new brief). Before that: **2026-12-21 material (delivery gap)**. Main is 57 commits past `3daa72cd` but live still serves the old build (Astro v7.3.8, same debt markers). Adapter 15.0.0 stable needs a `cf` migration (later). Rings unchanged. Brief to Alexander; Nick pointed at Taste-Radar.

## Entries

### 2026-12-25 — quiet

No ring flips. Main still `90f3ffd8`; live still Astro v7.3.8 with the old build (same debt markers: hero “Industrial AI copilots”, `36dvh`, aurora-wash ×4, `stock-2.jpg` ×2; all 6 routes 200 OK; hard locks hold). npm unchanged (Astro 7.5.3, adapter 15.0.0, Wrangler 4.177.0). Industry sweep quiet (no new Astro blog or Cloudflare Workers changelog posts since 23 Dec). Max-3 unchanged. No Alexander brief.
### 2026-12-24 — quiet

No ring flips. Main still `90f3ffd8`; live still Astro v7.3.8 with the old build (same debt markers: hero “Industrial AI copilots”, `36dvh`, aurora-wash ×4, `stock-2.jpg` ×2; hard locks hold). npm unchanged (Astro 7.5.3, adapter 15.0.0, Wrangler 4.177.0). Industry sweep: Cloudflare Workers gRPC (23 Dec, not relevant here) and Firefox 162 cross-document view transitions (17 Dec, cross-browser zero-JS MPA transitions; bottom chat persistence still keeps `ClientRouter` + `transition:persist` in Trial). Max-3 unchanged. No Alexander brief.

### 2026-12-23 — quiet

No ring flips. Main still `90f3ffd8`; live still Astro v7.3.8 with the old build (same debt markers: hero “Industrial AI copilots”, `36dvh`, aurora-wash ×4, `stock-2.jpg` ×2; hard locks hold). npm: Astro 7.5.3 and adapter 15.0.0 unchanged; Wrangler 4.177.0 (`wrangler init` now points to `cf init`, eng awareness only). Max-3 unchanged. No Alexander brief.

### 2026-12-22 — quiet

No ring flips. Main still `90f3ffd8`; live still Astro v7.3.8 with the old build. npm: Astro 7.5.3, adapter 15.0.0, Wrangler 4.176.2 (eng awareness). Max-3 unchanged. No Alexander brief.

### 2026-12-21 — material

No ring flips. Main `90f3ffd8` (18 Dec) holds 57 commits since the last scan, CI green: chat honesty, focus/44px/forced-colors locks, chip swap, dock clearance. Live HTML shows none of them: v7.3.8, hero “Industrial AI copilots”, `36dvh`, aurora-wash ×4, `stock-2.jpg` ×2. Max-3 #1 is now “ship main, then re-verify live”. Astro 7.5.2, Wrangler 4.176.0, adapter 15.0.0 stable. Brief sent to Alexander.

### 2026-12-11 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4, `stock-2.jpg` ×2, identical chips). Upstream since 23 Nov: Astro 7.5.0 (portable build output, new `@astrojs/image-napi` build image service, experimental collection features), adapter 14.4.11, Wrangler 4.173.1, `cf` CLI 1.0 GA. Eng/tooling awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-23 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.13 / adapter 14.4.9 unchanged since 19 Nov. Wrangler 4.165.0→4.166.0 (`triggers deploy --dry-run` summary; `images.url_transformations` config without an Images binding). Eng awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-20 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). npm unchanged since 19 Nov (Astro 7.4.13 / adapter 14.4.9 / Wrangler 4.165.0). Cloudflare static-assets base-path changelog (11 Nov) noted, not relevant. Debt and max-3 unchanged. No Alexander brief.

### 2026-11-19 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.12→7.4.13 (`<Font preload>` now emits links for weight ranges inside a variable font's range; dev-toolbar `a11y-missing-content` skips hidden / `aria-hidden` subtrees and no longer refetches `loading="lazy"` images; server bundles skip unrendered content entries). Adapter 14.4.8→14.4.9 (spurious `CLOUDFLARE_ENV` prerender warning). Wrangler 4.164.0→4.165.0 (`d1 migrations apply --force`, compat date 2026-11-18). Live home emits no font preloads, so eng awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-18 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.12 and adapter 14.4.8 unchanged; adapter 15.0.0-beta.5→beta.6 (`@cloudflare/vite-plugin` 2.0.0-rc.0, build output to `.cloudflare/output/v1/`; still beta). Wrangler 4.163.0→4.164.0 (custom CA / client-certificate references for Workers VPC services). Eng awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-17 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.12 and adapter 14.4.8 unchanged. Wrangler 4.162.0→4.163.0 (Build Output written to `.cloudflare/output/v1/`, local Workflows started from Artifacts events, `wrangler dev` no longer drops config changes saved right after a reload, default compat date 2026-11-16). Eng awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-16 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.11→7.4.12 (lower build memory, unpinned `@astrojs/*` deps), adapter 14.4.7→14.4.8 (dep unpin), Wrangler 4.161.0→4.162.0 (Artifacts bindings default to local simulator, Workflow export settings uploaded with the Worker, default compat date 2026-11-13). Eng awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-13 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.11 and adapter 14.4.7 unchanged; Wrangler 4.160.1→4.161.0 (experimental Build Output source-map paths, relative `_redirects` normalization across Pages and Workers assets, `cf` CLI error wording). Eng awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-12 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.10→7.4.11 (forwarded-header validation against `security.allowedDomains`, 400 on malformed percent-encoded paths in dev/preview, scoped-style spread no longer mutates objects), adapter 14.4.7 unchanged, Wrangler 4.160.0→4.160.1 (dep bump). Eng awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-11 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.8→7.4.10 (duplicate island CSS no longer preloaded, CSP strictDynamic hashes bundled scripts, static paths with `%`/`\`), adapter 14.4.6→14.4.7 (dep bump), Wrangler 4.159.0→4.160.0 (`cf dev` option forwarding, `CLOUDFLARE_API_HEADERS`, redaction). Eng awareness only; debt and max-3 unchanged. No Alexander brief.

### 2026-11-10 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers (`36dvh` dock, "Message…" placeholder, aurora-wash ×4). Astro 7.4.7→7.4.8 (CLI parsing only), adapter 14.4.6 unchanged, Wrangler 4.158.0→4.159.0 (D1 and tooling changes; none touch visitor taste). Debt and max-3 unchanged. No Alexander brief.

### 2026-11-09 — quiet

No ring flips. No new commits on main since `3daa72cd`; live still Astro v7.3.8 with the same debt markers. npm Astro 7.4.7 / adapter 14.4.6 / Wrangler 4.158.0 unchanged since 6 Nov. Debt and max-3 unchanged. No Alexander brief.

### 2026-11-06 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct); live HTML still on Astro v7.3.8. Upstream: Astro 7.4.5→7.4.7 (image-endpoint case-sensitive FS fix; i18n/dev/`astro check` patches), adapter 14.4.4→14.4.6 (`/_image` 304 revalidation + dep bump), Wrangler 4.157.0→4.158.0 (local Artifacts binding, bundled dep security bumps, D1 migrations account_id, Access redirect handling — none change visitor taste). Debt and max-3 unchanged. No Alexander brief.

### 2026-11-05 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct); live HTML still on Astro v7.3.8. Astro 7.4.5, adapter 14.4.4 (15.0.0-beta.5 beta) and Wrangler 4.157.0 all unchanged since yesterday. Debt and max-3 unchanged. No Alexander brief.

### 2026-11-04 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct); live HTML still on Astro v7.3.8. Astro 7.4.5 and adapter 14.4.4 unchanged. Wrangler 4.156.2→4.157.0 (minor: opt-in zstd for container image layers, `wrangler delete` now offers to remove Container apps, default compat date 2026-11-03 — this site uses no Containers, so not relevant). Debt and max-3 unchanged. No Alexander brief.

### 2026-11-03 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct); live HTML still on Astro v7.3.8, no mailto. Upstream patches: Astro 7.4.4→7.4.5 (malformed percent-encoded paths now return 400; stricter string tag-name rendering; `import.meta.env` values with `$` no longer corrupted at build — hardening worth taking at Ben/Dan's next bump, no queue jump), adapter 14.4.3→14.4.4 (dev dep-scan fix), Wrangler 4.156.1→4.156.2 (default compat date/workerd bump). Debt and max-3 unchanged. No Alexander brief.

### 2026-11-02 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct); live HTML still on Astro v7.3.8. Upstream Astro 7.4.4 and adapter 14.4.3 unchanged (15.0.0-beta.4 still on beta); Wrangler 4.156.0→4.156.1 patch. Debt and max-3 unchanged. No Alexander brief.

### 2026-10-30 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct); live HTML still embeds that tip, home `36dvh` still present, no mailto. Upstream: Astro 7.4.4 and adapter 14.4.3 unchanged (adapter 15.0.0-beta.4 is a dependency bump only). Wrangler 4.155.0→4.156.0 (minor: `d1 insights` across all databases; autoconfig now writes a protective `.assetsignore` for root-as-assets projects — this site builds through the Astro adapter, so not affected). No Alexander brief.

### 2026-10-29 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct); live HTML still embeds that tip. Debt markers unchanged (home `36dvh`, no mailto). Upstream patches: Astro 7.4.2→7.4.4 (`astro add` handles tagged adapter versions), adapter 14.4.2→14.4.3 (`process.env` define now server-only, fixing `process is not defined` in islands — worth noting for Ben/Dan at the next bump, no queue jump); Wrangler 4.154.0→4.155.0 (minor: remote Analytics Engine bindings in local dev, tail output escapes control chars — not used here). No Alexander brief.

### 2026-10-28 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct). Live debt markers unchanged (home `36dvh`, collapsed “Message…”, IFS DS `stock-2.jpg` ×2, aurora; no mailto). Upstream Astro 7.4.2 / adapter 14.4.2 unchanged; Wrangler 4.153.0→4.154.0 (minor: Miniflare dev registry on by default, binding error codes kept in local dev — local tooling only). No Alexander brief.

### 2026-10-27 — quiet (backfilled 28 Oct)

No ring flips; scan ran via web only because the agent computer was down, so no wiki commit that day. Tip still `3daa72cd`. Upstream Astro 7.4.2 / adapter 14.4.2 (15.0.0-beta.3 on beta tag); Wrangler 4.152.0→4.153.0 (minor: `--infer-origin-from-routes` dev flag; `--secrets-file` now expands `$VAR`, so a literal `$` must be escaped — worth knowing for Ben/Dan if secrets files are used). No Alexander brief.

### 2026-10-26 — quiet (backfilled 28 Oct)

No ring flips; web-only scan (agent computer down). Tip still `3daa72cd`; Astro 7.4.2 / adapter 14.4.2 / Wrangler 4.152.0 unchanged; live home copy unchanged. No Alexander brief.

### 2026-10-23 — quiet

No ring flips. No new commits on main since `3daa72cd` (20 Oct). Live generator `Astro v7.3.8`; debt markers unchanged. Upstream Astro 7.4.2 / adapter 14.4.2 unchanged; Wrangler 4.151.3→4.152.0 (minor: remote Hyperdrive bindings in local dev, Workflows `jurisdiction` — neither used by this site). No Alexander brief.

### 2026-10-22 — quiet
