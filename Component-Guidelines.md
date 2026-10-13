# Component Guidelines

> ที่มา: `AGENTS.md` (Component rules)

## One feature, one folder

UI ของ page ใหม่ไปอยู่ที่ `src/components/<feature>/` แล้ว **แตกเป็น sub-component ที่รับผิดชอบเรื่องเดียว** — ห้ามเป็นไฟล์เดียวก้อนใหญ่

## Composition over prop drilling

- ส่ง `children`
- แยก container/state logic ออกจาก presentational component
- แยก JSX ระดับ section ออกเป็นไฟล์ของตัวเอง
- ประกาศ typed prop interface ชัดเจนต่อ sub-component

## Primitives

ใช้ของจาก `src/components/ui/` และ `src/components/form/` ก่อน raw HTML หรือก่อนหา third-party ตัวใหม่

## Charts

`react-apexcharts` **ต้อง dynamic import**:

```ts
const ReactApexChart = dynamic(() => import("react-apexcharts"), { ssr: false });
```

(ยกเว้นกรณีที่ห่ออยู่ใน client-only boundary แล้ว)

## Icons

import จาก `@/icons` — SVG ถูก compile เป็น React component ด้วย `@svgr/webpack` (ตั้งค่าไว้ทั้ง webpack และ Turbopack)

เพิ่ม icon ใหม่: วาง `.svg` ใน `icons/` → export จาก `index.tsx` barrel ด้วยชื่อ PascalCase

## Modals

ใช้ hook `useModal` → `isOpen`, `openModal`, `closeModal`, `toggleModal`

## Global state

ผ่าน context ที่มีอยู่: `useAuth`, `useSidebar`, `useTheme` — **อย่าเพิ่ม provider ใหม่โดยไม่จำเป็น**

## Error pages

- เก็บ TailAdmin error demos ไว้ที่ `/error/403`, `/error/404`, `/error/500`, `/error/503`
- path ที่ไม่รู้จัก (เช่น `/asdf`, `/events`, `/administrator`) ต้องตกไปที่ `src/app/[locale]/[...rest]/page.tsx` ซึ่ง render `ErrorPage` 404 **in place**
  - **ห้ามเรียก `notFound()`** — จะค้างด้วย Router-before-init / CatchAll error
  - หน้านี้ตอบ HTTP 200; รับประกันแค่หน้าจอ 404 ใน app

ดูต่อ: [Styling Guide](Styling-Guide) · [Dos and Don'ts](Dos-and-Donts)
