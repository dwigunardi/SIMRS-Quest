# 07 · Instalasi, setup awal, dan daftar paket

> **Status:** Draf · **Diperbarui:** 2026-11-29
>
> **Ringkasan:** cara menyiapkan repo v2 dari nol sampai halaman kosong ter-deploy (fase 0 di
> [04](04-migrasi-dari-v1.md#urutan-pemindahan-usulan)), isi berkas boilerplate, dan daftar paket per workspace
> beserta alasannya. Versi paket **tidak** ditulis di sini: pasang versi stabil terbaru saat inisialisasi, lalu catat
> versinya di [tabel versi](#versi-yang-terpasang).

## Prasyarat

| Kebutuhan | Keterangan |
|---|---|
| Node.js | LTS aktif (24.x saat dokumen ini ditulis). Dikunci di `.nvmrc` dan `engines` |
| npm | Bawaan Node. Dipakai untuk workspaces (ADR-003) |
| Git | + akun GitHub untuk repo dan CI |
| Editor | VS Code + ekstensi ESLint, Prettier, Prisma, Tailwind CSS IntelliSense |
| Akun layanan | Vercel (hosting), Neon (Postgres, region Singapura), Google Cloud dan GitHub (aplikasi OAuth). Dibuat saat fase yang membutuhkannya |

Tidak butuh Docker untuk pengembangan harian: database dev memakai branch Neon. Docker hanya untuk jalan keluar ke
VPS (ADR-011).

## Langkah setup (fase 0)

Urutan ini menghasilkan monorepo kosong yang lolos CI dan ter-deploy. Setiap langkah diakhiri pemeriksaan.

1. **Repo dan root workspace**
   ```
   mkdir <nama-repo> && cd <nama-repo>
   git init
   npm init -y
   npm install -D turbo typescript prettier
   ```
   Isi `package.json` root, `turbo.json`, `.nvmrc`, `.gitignore`, `.env.example` seperti di
   [boilerplate](#boilerplate-berkas-root). Salin `docs/` dari repo v1, lalu salin `docs/AGENTS.md` dan
   `docs/CLAUDE.md` ke root.

2. **App Next.js**
   ```
   npx create-next-app@latest apps/web --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm
   ```
   Hapus `package-lock.json` dan `node_modules` di `apps/web` (lockfile hanya satu, di root). Ganti `name` di
   `apps/web/package.json` menjadi `@repo/web`. Susun folder `src/` sesuai [03](03-arsitektur.md#isi-appswebsrc).

3. **Paket konfigurasi bersama** `packages/config`: `tsconfig.base.json`, konfigurasi ESLint, dan Prettier
   (lihat [boilerplate paket](#boilerplate-paket)).

4. **Paket kosong** untuk setiap paket di [03](03-arsitektur.md#struktur-monorepo), masing-masing dengan
   `package.json`, `tsconfig.json`, `src/index.ts`, dan `README.md` satu kalimat. Mulai dari `contracts`, `track-model`,
   dan `progress`; paket lain dibuat saat fasenya tiba.

5. **Aturan lint** di `packages/config`: aturan lapisan dan batas FE/BE, aturan gaya kode (ADR-013), dan dependensi
   yang tidak dideklarasikan (ADR-003). Uji dengan sengaja menulis impor terlarang: `npm run lint` harus gagal.

6. **Tes**: Vitest di paket murni (`npm install -D vitest -w @repo/progress`), Playwright di `apps/web`
   (`npm init playwright@latest` di dalam `apps/web`, lalu pindahkan tes ke `apps/web/e2e/`).

7. **Database** (boleh ditunda sampai fase 4): Prisma di `packages/db`, branch Neon untuk dev, `npm run db:migrate`.

8. **CI**: `.github/workflows/ci.yml` menjalankan `npm ci` → `typecheck` → `lint` → `test` → `build`.

9. **Deploy**: hubungkan repo ke Vercel, root project `apps/web`, region fungsi Singapura. Preview per PR aktif.

**Fase 0 selesai bila:** `npm install` dan `npm run dev` jalan di laptop bersih, CI hijau, impor terlarang terdeteksi
lint, dan halaman kosong ter-deploy di URL preview.

## Boilerplate berkas root

```jsonc
// package.json
{
  "name": "<nama-repo>",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "engines": { "node": ">=24" },
  "scripts": {
    "dev": "turbo run dev --filter=@repo/web",
    "build": "turbo run build",
    "typecheck": "turbo run typecheck",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "e2e": "npm run e2e -w @repo/web",
    "db:migrate": "npm run migrate -w @repo/db",
    "format": "prettier --write ."
  },
  "devDependencies": { "turbo": "…", "typescript": "…", "prettier": "…" }
}
```

```jsonc
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": [".next/**", "!.next/cache/**", "dist/**"] },
    "typecheck": { "dependsOn": ["^typecheck"] },
    "lint": {},
    "test": { "dependsOn": ["^build"] },
    "dev": { "cache": false, "persistent": true }
  }
}
```

```
# .env.example (nama variabel saja; nilai asli di .env.local dan pengaturan Vercel)
DATABASE_URL=
BETTER_AUTH_SECRET=
BETTER_AUTH_URL=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
```

`.gitignore` minimal: `node_modules/`, `.next/`, `dist/`, `.turbo/`, `.env*.local`, `.env`, `coverage/`,
`playwright-report/`, `test-results/`, `packages/db/src/generated/`.

## Boilerplate paket

Paket internal **tidak di-build terpisah**: diekspor langsung dari sumber TypeScript, dan Next.js mentranspilasinya
(`transpilePackages`). Lebih sederhana untuk satu orang dan tanpa langkah build tambahan. Pengecualian: `db` (butuh
`prisma generate`).

```jsonc
// packages/contracts/package.json (pola untuk semua paket)
{
  "name": "@repo/contracts",
  "private": true,
  "type": "module",
  "exports": { ".": "./src/index.ts" },
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "test": "vitest run"
  },
  "dependencies": { "zod": "…" },
  "devDependencies": { "@repo/config": "*", "vitest": "…" }
}
```

```jsonc
// packages/contracts/tsconfig.json
{ "extends": "@repo/config/tsconfig.base.json", "include": ["src"] }
```

```jsonc
// packages/config/tsconfig.base.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "noEmit": true
  }
}
```

```ts
// apps/web/next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  output: 'standalone', // jalan keluar ke Docker/VPS (ADR-011)
  transpilePackages: ['@repo/contracts', '@repo/progress', '@repo/track-model', '@repo/curriculum-sql',
    '@repo/grader-sql', '@repo/sql-engine', '@repo/sql-tools', '@repo/services', '@repo/auth', '@repo/db'],
};

export default nextConfig;
```

Paket internal dipakai dengan versi `"*"`, mis. `"@repo/contracts": "*"` di `apps/web/package.json`; npm workspaces
menautkannya ke folder lokal.

**Prisma** (`packages/db`): skema di `prisma/schema.prisma`, client dibangkitkan ke `src/generated/` (tidak di-commit),
dan `src/createDatabaseClient.ts` membuat client dengan driver adapter Neon. Ikuti panduan resmi versi Prisma yang
terpasang untuk letak konfigurasi (`prisma.config.ts`) dan generator. Model pertama: `ProgressEvent`, `V1Baseline`,
`UserTrackStats` (lihat [03](03-arsitektur.md#tabel-usulan-nama-final-ditentukan-saat-implementasi)), ditambah model
Better Auth yang dibangkitkan CLI-nya.

## Daftar paket per workspace

Status: **Disetujui** = sudah diputuskan di ADR; **Perlu persetujuan** = belum disetujui pemilik;
**Bawa dari v1** = dipasang hanya saat fitur v1 yang memakainya dipindah.

### Root

| Paket | Jenis | Untuk apa | Status |
|---|---|---|---|
| `turbo` | dev | menjalankan tugas antar workspace dengan cache | Disetujui (ADR-003) |
| `typescript` | dev | kompiler TypeScript | Disetujui |
| `prettier` | dev | format kode | Disetujui (ADR-013) |

### `packages/config`

| Paket | Jenis | Untuk apa | Status |
|---|---|---|---|
| `eslint`, `typescript-eslint` | dev | lint TypeScript dan aturan gaya kode | Disetujui (ADR-013) |
| `eslint-config-next` | dev | aturan Next.js dan React Hooks | Disetujui (bawaan create-next-app) |
| `eslint-plugin-boundaries` | dev | aturan lapisan dan batas FE/BE/BERSAMA, impor fitur lewat `index.ts` | **Perlu persetujuan** |
| `eslint-plugin-import-x` | dev | `no-extraneous-dependencies`: paket wajib mendeklarasikan dependensinya (npm tidak ketat) | **Perlu persetujuan** |
| `prettier-plugin-tailwindcss` | dev | urutan class Tailwind yang konsisten | **Perlu persetujuan** (opsional) |

### `apps/web`

| Paket | Jenis | Untuk apa | Status |
|---|---|---|---|
| `next`, `react`, `react-dom` | prod | framework | Disetujui (ADR-001) |
| `tailwindcss`, `@tailwindcss/postcss` | dev | styling | Disetujui (ADR-008) |
| `@radix-ui/react-*` | prod | primitif aksesibel; dipasang per komponen yang dipakai (dialog, tabs, accordion, navigation-menu seperti v1) | Disetujui (ADR-008) |
| `class-variance-authority`, `clsx`, `tailwind-merge` | prod | varian dan penggabungan class (pola shadcn/ui, sudah di v1) | Disetujui (ADR-008) |
| `lucide-react` | prod | ikon | Disetujui (ADR-008) |
| `zustand` | prod | store progres | Disetujui (ADR-015) |
| `dexie` | prod | IndexedDB | Disetujui (ADR-016) |
| `zod` | prod | validasi form di client dan respons HTTP | Disetujui (ADR-007) |
| `better-auth` | prod | client auth (`createAuthClient`) | Disetujui (ADR-006) |
| `@playwright/test` | dev | E2E | Disetujui (ADR-012) |
| `vitest` | dev | unit test kode web | Disetujui (ADR-012) |
| `motion` (penerus `framer-motion`) | prod | animasi Beranda/landing | **Bawa dari v1** |
| `canvas-confetti` | prod | perayaan misi selesai | **Bawa dari v1** |
| `embla-carousel-react`, `embla-carousel-autoplay` | prod | carousel landing | **Bawa dari v1** |
| `cobe` | prod | globe di Beranda | **Bawa dari v1** |
| `@icons-pack/react-simple-icons` | prod | logo teknologi di katalog | **Bawa dari v1** |

Font: v1 memakai `@fontsource/*`. Di v2 diganti `next/font` (bawaan Next.js), jadi paket font tidak dipasang.

### `packages/*`

| Workspace | Paket | Untuk apa | Status |
|---|---|---|---|
| `contracts` | `zod` | skema kontrak | Disetujui (ADR-007) |
| `db` | `prisma` (dev), `@prisma/client`, `@prisma/adapter-neon`, `@neondatabase/serverless` | ORM, migrasi, koneksi Neon serverless | Disetujui (ADR-005) |
| `auth` | `better-auth` | konfigurasi server auth + adapter Prisma bawaannya | Disetujui (ADR-006) |
| `services` | — (hanya paket internal) | logika backend | — |
| `sql-engine` | `sql.js`; `@types/sql.js` (dev) | SQLite di browser/Node | Disetujui (ADR-010) |
| `progress`, `track-model`, `curriculum-sql`, `grader-sql`, `sql-tools` | — (hanya paket internal) | kode murni dari v1 | — |
| semua paket murni | `vitest` (dev) | unit test | Disetujui (ADR-012) |

Paket yang **sengaja tidak dipasang** (ditolak di ADR-014/015/016): TanStack Query, SWR, react-hook-form, Sonner,
axios, Redux, `idb`, next-safe-action, ts-rest.

## Versi yang terpasang

Isi saat inisialisasi (dari `npm ls --depth=0 --workspaces`), lalu perbarui setiap kali naik versi mayor.

| Paket | Versi | Tanggal |
|---|---|---|
| Node.js | | |
| next | | |
| react | | |
| typescript | | |
| prisma | | |
| better-auth | | |
| tailwindcss | | |
| zod | | |
| zustand | | |
| dexie | | |
| turbo | | |

## Pertanyaan terbuka

1. Setujui `eslint-plugin-boundaries` dan `eslint-plugin-import-x` (penjaga aturan lapisan dan dependensi)?
2. Pasang `prettier-plugin-tailwindcss` (opsional)?
