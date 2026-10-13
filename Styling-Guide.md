# Styling Guide

> ที่มา: `AGENTS.md` (Styling rules)

**Tailwind CSS v4** — ธีมอยู่ใน `src/app/globals.css` ใต้ `@theme`
**ไม่มี `tailwind.config`** และ **ห้ามสร้าง** (v4 ตั้งค่าผ่าน `globals.css`)

## ใช้ theme tokens เสมอ ห้าม hardcode

| หมวด | Tokens |
|---|---|
| **Colors** | `brand`, `gray`, `blue-light`, `orange`, `success`, `error`, `warning` scales (`25`–`950`) + `theme-pink-500` / `theme-purple-500` |
| **Typography** | `font-outfit`, `text-theme-xs/sm/xl`, `text-title-sm/md/lg/xl/2xl` |
| **Shadows** | `shadow-theme-xs/sm/md/lg/xl`, `shadow-focus-ring`, `shadow-slider-navigation`, `shadow-tooltip`, `shadow-datepicker` |
| **Breakpoints** | custom `2xsm` (375px), `xsm` (425px), `3xl` (2000px) + defaults |
| **Z-index** | `z-1`, `z-9`, `z-99`, … `z-999999` |

> **ห้าม hardcode hex color ใน `className`**
> ข้อยกเว้นที่ยอมรับแล้ว: chart option objects (เช่น `ApexOptions.colors`) — ให้ copy ค่า hex จาก `@theme` palette เช่น `#465fff` = `brand-500`

## Dark mode

เป็น **class-based** (`@custom-variant dark (&:is(.dark *))`) ขับด้วย `ThemeContext` (light / dark / auto)

**ทุก element ที่มี style ต้องมี `dark:` variant ของตัวเอง**

## CSS Logical Properties (RTL & i18n)

ห้ามใช้ physical directional utilities เมื่อมี logical equivalent — physical `left`/`right` จะพังใน RTL

| เรื่อง | ✅ ใช้ | ❌ ห้าม |
|---|---|---|
| Margins | `ms-*` / `me-*` | `ml-*` / `mr-*` |
| Padding | `ps-*` / `pe-*` | `pl-*` / `pr-*` |
| Positioning / Insets | `start-*` / `end-*` | `left-*` / `right-*` |
| Borders | `border-s-*` / `border-e-*` | `border-l-*` / `border-r-*` |
| Border radius | `rounded-s-*` / `rounded-e-*` / `rounded-ss-*` / `rounded-se-*` / `rounded-es-*` / `rounded-ee-*` | `rounded-l-*` / `rounded-r-*` และ corner combo แบบ `rounded-t-*` |
| Text alignment | `text-start` / `text-end` | `text-left` / `text-right` |

### Directional icons & transforms

- glyph ที่มีทิศทาง (back/forward arrow, breadcrumb chevron, next/prev icon) ต้องพลิกใน RTL ด้วย `rtl:rotate-180` หรือ `rtl:-scale-x-100`
- off-canvas drawer และ element ที่เลื่อน ต้อง mirror การ translate เช่น `-translate-x-full rtl:translate-x-full`
- ใช้ `ltr:*` / `rtl:*` modifier เมื่อต้อง override ทิศทางชัดเจน หรือจัดการ style ของ third-party

## Utilities ที่มีอยู่แล้ว

`globals.css` มี `@utility` ให้ใช้ซ้ำแล้ว — `menu-item-*`, `menu-dropdown-*`, `custom-scrollbar`, `no-scrollbar`, … **ใช้ของที่มีก่อนคิดใหม่**

## Third-party CSS overrides

override ของ ApexCharts ฯลฯ อยู่ **ท้ายไฟล์** `globals.css` — เพิ่มที่นั่น และเขียนสไตล์ `@apply` ให้เข้ากับของเดิม
