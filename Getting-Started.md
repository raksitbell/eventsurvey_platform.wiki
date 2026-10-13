# Getting Started

> ที่มา: `README.md`

## Prerequisites

- **Node.js 20.9** หรือใหม่กว่า

## Setup

```bash
npm install
```

สร้างไฟล์ `.env.local`:

```bash
MOCK_API_BASE_URL=https://eventmockapi.vercel.app
NEXT_PUBLIC_API_BASE_URL=https://eventmockapi.vercel.app
```

Frontend เรียก `/api/*` ของโปรเจกต์เอง แล้ว Route Handler ดึง/ผูกข้อมูลจาก mock API — ดู [BFF and Data Binding](BFF-and-Data-Binding)

```bash
npm run dev
```

เปิด http://localhost:3000/login

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Development server (Turbopack) |
| `npm run dev:webpack` | Development server บน webpack |
| `npm run build` | Production build |
| `npm run start` | Start production server |
| `npm run lint` | ESLint |

## Demo accounts

รหัสผ่านทุกบัญชี: `password123`

| Email | Role | Landing |
|---|---|---|
| `admin@example.com` | `super_admin` | `/admin` |
| `owner@example.com` | `event_owner` | `/event` |
| `nicha@example.com` | `sub_user` | `/event` |

> บัญชีเหล่านี้เป็นข้อมูล mock สำหรับ development เท่านั้น

## Stack

- **Next.js 16** (App Router, ตั้งค่าไว้ทั้ง Turbopack และ webpack) · **React 19** · strict **TypeScript**
- **Tailwind CSS v4** (ธีมอยู่ใน `src/app/globals.css` — ไม่มี `tailwind.config`)
- **next-intl v4** — locales `th` (default) / `en`, `localePrefix: "never"`
- **ApexCharts** สำหรับ dashboard charts
- Path alias: `@/*` → `src/*`

> **สำคัญ:** Next.js เวอร์ชันนี้อาจต่างจากที่โมเดล/เอกสารทั่วไปรู้จัก — อ่าน guide ที่ `node_modules/next/dist/docs/` ก่อนเขียนโค้ด และสังเกต deprecation notices

## ก้าวต่อไป

[Project Structure](Project-Structure) → [Coding Conventions](Coding-Conventions) → [Dos and Don'ts](Dos-and-Donts)
