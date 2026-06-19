# Vibes Plug — Claude Skills Collection

Koleksi 20 Claude Skills siap pakai untuk pengembangan SaaS, web modern, dan praktik rekayasa perangkat lunak tingkat lanjut.

[English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

---

<a name="bahasa-indonesia"></a>
## 🇮🇩 Bahasa Indonesia

### Tentang
Setiap skill adalah file `.skill` yang siap diinstal ke Claude — berisi panduan mendalam, pola kode, dan best practice untuk domain tertentu. Claude otomatis memuat skill yang relevan saat kamu bertanya tentang topik terkait.

### Cara Install

1. Download file `.skill` yang kamu butuhkan dari folder [`/skills`](./skills)
2. Buka **Claude.ai** (atau Claude Desktop) → **Settings → Capabilities → Skills**
3. Klik **Upload skill** → pilih file `.skill` yang sudah didownload
4. Skill langsung aktif — Claude akan memakainya otomatis saat relevan

> 💡 Bisa install lebih dari satu skill sekaligus. Skill saling melengkapi (mis. `senior-frontend` + `tailwind-expert` + `ui-ux-pro-max` dipakai bersamaan saat membangun UI).

### Daftar Skill

| Skill | Deskripsi Singkat |
|-------|-------------------|
| `brainstorming` | Protokol brainstorming + Design Document template, panduan web modern 2026 |
| `senior-frontend` | React 19, Next.js 15 App Router, Tailwind v4 |
| `senior-fullstack` | Drizzle, Redis, BullMQ, Docker, CI/CD, Playwright |
| `python-programming-expert` | Python 3.12+, FastAPI, Pydantic v2, async, uv |
| `rust-programming-expert` | Rust 2024, Tokio, Axum, SQLx, Clap |
| `bun-runtime-expert` | Bun.serve, Bun.sql, Bun.s3, bun:test |
| `saas-mvp-launcher` | Roadmap & stack untuk launching SaaS MVP 4-8 minggu |
| `saas-multi-tenant` | Row-Level Security & isolasi multi-tenant |
| `supabase-security-expert` | Audit keamanan RLS, auth, storage Supabase |
| `firebase-security-expert` | Firebase Security Rules, App Check, service account |
| `secure-fuzz-testing` | Fuzzing dengan Atheris, cargo-fuzz, Go fuzz + sanitizer |
| `auto-doc-updater` | Sinkronisasi README, CHANGELOG, ADR otomatis |
| `ui-ux-pro-max` | Prinsip desain, aksesibilitas, HIG konsistensi |
| `tailwind-expert` | Tailwind CSS v4 CSS-first config & migrasi v3→v4 |
| `scalability-clean-code` | SOLID, Clean Architecture, horizontal scaling |
| `seo` | SEO tradisional + GEO (AI) + AEO (answer engine) |
| `tauri-expert` | Tauri v2 — Rust backend, IPC, capabilities |
| `token-saver` | Protokol respons minimal/hemat token |
| `app-analyzer-optimizer` | Audit arsitektur, dependensi, performa aplikasi |
| `prd-architect` | Wajib PRD sebelum generate kode untuk proyek baru |

### Struktur Repo
```
vibes-plug/
├── README.md
├── skills/              ← file .skill siap install (download dari sini)
│   ├── senior-frontend.skill
│   ├── senior-fullstack.skill
│   └── ...
└── src/                 ← source SKILL.md (untuk yang mau edit/kontribusi)
    ├── senior-frontend/SKILL.md
    └── ...
```

### Kontribusi
1. Fork repo ini
2. Edit/tambah `SKILL.md` di folder `/src/<nama-skill>/`
3. Package dengan skill-creator: `python -m scripts.package_skill src/<nama-skill> skills/`
4. Submit Pull Request

### Lisensi
MIT — bebas pakai, modifikasi, dan distribusikan ulang.

---

<a name="english"></a>
## 🇬🇧 English

### About
Each skill is a ready-to-install `.skill` file for Claude — containing in-depth guidance, code patterns, and best practices for a specific domain. Claude automatically loads the relevant skill when you ask about a related topic.

### How to Install

1. Download the `.skill` file you need from the [`/skills`](./skills) folder
2. Open **Claude.ai** (or Claude Desktop) → **Settings → Capabilities → Skills**
3. Click **Upload skill** → select the downloaded `.skill` file
4. The skill is active immediately — Claude will use it automatically when relevant

> 💡 You can install multiple skills at once. Skills complement each other (e.g. `senior-frontend` + `tailwind-expert` + `ui-ux-pro-max` are commonly used together when building UI).

### Skill List

See the table above (same for both languages) — all 20 skills cover frontend, backend, security, SaaS architecture, testing, documentation, SEO/GEO, and process guardrails.

### Repo Structure
```
vibes-plug/
├── README.md
├── skills/              ← ready-to-install .skill files (download here)
│   ├── senior-frontend.skill
│   ├── senior-fullstack.skill
│   └── ...
└── src/                 ← SKILL.md source (for editing/contributing)
    ├── senior-frontend/SKILL.md
    └── ...
```

### Contributing
1. Fork this repo
2. Edit/add `SKILL.md` under `/src/<skill-name>/`
3. Package using skill-creator: `python -m scripts.package_skill src/<skill-name> skills/`
4. Submit a Pull Request

### License
MIT — free to use, modify, and redistribute.
