# Internationalization (next-intl)

> ที่มา: `AGENTS.md` (Internationalization rules)

Locales: **`th` (default)** / **`en`** · `localePrefix: "never"`

## Navigation & Routing

**สำคัญที่สุด:** import navigation primitives (`Link`, `useRouter`, `usePathname`, `redirect`) จาก **`@/i18n/navigation`** เท่านั้น — ห้ามจาก `next/link` หรือ `next/navigation`

```ts
// ✅
import { Link, useRouter, usePathname, redirect } from "@/i18n/navigation";

// ❌
import Link from "next/link";
import { useRouter } from "next/navigation";
```

Routing config รวมศูนย์ที่ `src/i18n/routing.ts` (`localePrefix: "never"`, `defaultLocale: "th"`)

## Translations

| Context | ใช้ |
|---|---|
| Client Components | `useTranslations("namespace")` |
| Server Components | `getTranslations("namespace")` จาก `next-intl/server` |

จัด translation keys เป็น nested feature namespaces เช่น `auth`, `adminHome`, `adminUsers`, `sidebar`

## Translation messages

- dictionaries อยู่ที่ `src/messages/<locale>.json` → `th.json`, `en.json`
- เพิ่ม/แก้ copy ที่ผู้ใช้เห็น **ต้องเพิ่ม key ครบทุกภาษา** ทั้ง `th.json` และ `en.json`

## Static Rendering & Server Components

- Static rendering ด้วย `generateStaticParams()` ทำงานผ่าน **`next/root-params`**
- server layouts/pages ภายใน `[locale]` **ไม่ต้อง** เรียก locale ต่อหน้า
- เดิมต้องใช้ `setRequestLocale(locale)` — **next-intl deprecate แล้ว**

> ⚠️ **ห้าม** เรียก `setRequestLocale()` ใน pages/layouts และ **ห้าม** ใช้ `requestLocale` ใน `src/i18n/request.ts`
> locale มาจาก `next/root-params` (`locale()`) ซึ่งอ่าน `[locale]` segment ตรง ๆ
> เอกสารและ tutorial ของ next-intl เองยังโชว์ `setRequestLocale` อยู่ — **ให้เมินในโปรเจกต์นี้**

## Language switcher

`components/common/LanguageSwitcher.tsx` (ใช้ที่หน้า login; user dropdown ก็สลับ locale ได้)

## RTL

เขียน CSS ด้วย logical properties เพื่อให้ RTL locale ในอนาคตใช้ได้ และใช้ `isRtl(locale)` ใน `src/i18n/languages.ts` เมื่อเพิ่มภาษา RTL — ดูรายละเอียดที่ [Styling Guide](Styling-Guide)
