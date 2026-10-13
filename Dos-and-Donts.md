# Dos and Don'ts

> ที่มา: `AGENTS.md` (Don'ts) — รวมกับดักที่เจอจริงในโปรเจกต์นี้

## Dependencies

- ❌ **ห้ามติดตั้ง package ใหม่โดยไม่ถามเจ้าของโปรเจกต์**

## Routing & navigation

- ❌ ห้าม import `Link`, `useRouter`, `usePathname`, `redirect` จาก `next/link` หรือ `next/navigation` — ใช้ **`@/i18n/navigation`** เสมอ
- ❌ ห้ามสร้าง page ตรง ๆ ใต้ `src/app/` นอก `[locale]` segment
- ❌ ห้ามเรียก `notFound()` — path ที่ไม่รู้จักต้องตกไป `src/app/[locale]/[...rest]/page.tsx` ที่ render `ErrorPage` 404 **in place** (`notFound()` จะค้างด้วย Router-before-init / CatchAll error)
- ❌ ห้าม match guarded area ใน `src/proxy.ts` ด้วย `startsWith()` — ใช้ `isArea()` (exact segment) เพราะ prefix match จะกลืน `/events`, `/administrator`, `/eventual`
- ❌ Wrong-area navigation ห้าม soft-navigate — ให้ render `ErrorPage` 403 **in place** ใน `AuthGuard` (soft-navigate จะค้างที่ `Loading...`)
- ✅ Auth transitions (login / logout / impersonate / stop) ใช้ `softGo()` / `router.replace()` จาก `AuthContext` — **ไม่มี** `hardRedirect()`

## Architecture

- ❌ ห้ามวาง React component หรือ UI ใน `src/core/` — `core/` เป็น pure logic/types
- ❌ ห้าม nest `services/` ใต้ `app/api/` — `src/services/` เป็น peer ของ `src/types/` แยกตาม area/page
- ❌ ห้ามเพิ่ม barrel `index.ts` re-export ใต้ `services/` หรือ `types/` — ให้ caller import path จริง

## i18n

- ❌ ห้าม hardcode ข้อความที่ผู้ใช้เห็น โดยไม่เพิ่ม key ทั้งใน `src/messages/th.json` **และ** `src/messages/en.json`
- ❌ ห้ามเรียก `setRequestLocale()` ใน pages/layouts และห้ามใช้ `requestLocale` ใน `src/i18n/request.ts` — ทั้งคู่ deprecated ใน next-intl; locale มาจาก `next/root-params` (`locale()`)
  - เอกสาร next-intl เองยังโชว์ `setRequestLocale` — **เมินในโปรเจกต์นี้**

## Styling

- ❌ ห้ามใช้ physical directional utilities (`ml-*`, `mr-*`, `pl-*`, `pr-*`, `left-*`, `right-*`, `border-l-*`, `border-r-*`, `rounded-l-*`, `rounded-r-*`, `text-left`, `text-right`) — ใช้ logical equivalent (`ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `border-s-*`, `border-e-*`, `rounded-s-*`, `rounded-e-*`, `text-start`, `text-end`)
- ❌ ห้าม hardcode hex color หรือค่า pixel ใน `className` — ใช้ `@theme` tokens
- ❌ ห้ามสร้าง `tailwind.config` — Tailwind v4 ตั้งค่าผ่าน `globals.css`

## Components

- ❌ ห้าม import `react-apexcharts` แบบ static — ใช้ `next/dynamic` กับ `ssr: false` เสมอ (ยกเว้นห่อใน client-only boundary แล้ว)
- ✅ เก็บ TailAdmin error demos ไว้ที่ `/error/403`, `/error/404`, `/error/500`, `/error/503`

## Next.js version

> **This is NOT the Next.js you know**
> เวอร์ชันนี้มี breaking changes — API, convention และโครงไฟล์อาจต่างจากที่คุณ (หรือ AI agent) คุ้นเคย
> **อ่าน guide ที่ `node_modules/next/dist/docs/`** (resolve จากตำแหน่งไฟล์ `AGENTS.md`; ใน monorepo package `next` อาจไม่เห็นจาก repo root) ก่อนเขียนโค้ด และสังเกต deprecation notices

### บล็อก `nextjs-agent-rules` ใน AGENTS.md

บล็อก `<!-- BEGIN:nextjs-agent-rules -->` ใน `AGENTS.md` ถูกเขียนและใส่กลับโดย `next dev` เอง (ดู `node_modules/next/dist/server/lib/generate-agent-files.js`)
การลบออกจาก diff จะทำให้มันถูกสร้างใหม่เป็น uncommitted change — commit ไปกับงานจะทำให้ tree สะอาด
