# Coding Conventions

> ที่มา: `AGENTS.md` (Conventions)

## เพิ่ม page ใหม่

วางใต้ route group ที่ตรงกัน:

| กรณี | ที่อยู่ |
|---|---|
| Auth (ไม่มี chrome) | `src/app/[locale]/(auth)/…` |
| Super admin | `src/app/[locale]/(admin)/admin/…` |
| Event workspace | `src/app/[locale]/(event)/event/…` |

**ห้ามวาง page ไว้นอก `[locale]`**

- `(admin)` และ `(event)` แชร์ dashboard shell เดียวกัน
- `(auth)` เป็น full-width ไม่มี sidebar/header

## เพิ่มอย่างอื่น

| ของ | ที่อยู่ |
|---|---|
| Domain logic / types ใหม่ | `src/core/<domain>/` และ `src/types/` — เก็บ UI ออกจาก `core/` |
| Component ใช้ซ้ำ | `components/<feature>/` ถ้าเจาะจง domain (`admin`, `auth`, …) ไม่งั้น `components/common/` หรือ `components/ui/` |
| Icon ใหม่ | วาง `.svg` ใน `icons/` แล้ว export จาก barrel `index.tsx` ด้วยชื่อ PascalCase — **ห้าม inline SVG markup ใน component** |

## Naming

| ประเภท | รูปแบบ | ตัวอย่าง |
|---|---|---|
| Component file | **PascalCase** + **default export** | `UsersTable.tsx` |
| Route file | lowercase | `page.tsx`, `layout.tsx` |
| Hook | camelCase | `useModal.ts` |

## Server vs Client Components

- Root `app/[locale]/layout.tsx` เป็น **Server Component** — ตั้ง `NextIntlClientProvider`, fonts, direction และ providers (`AuthProvider`, `ThemeProvider`, `SidebarProvider`)
- Interactive shell layouts เป็น **Client Components** — ใส่ `"use client"` ทุกครั้งที่ใช้ hooks, event handlers หรือ browser APIs

## Imports

ใช้ alias สำหรับ cross-folder import:

```ts
import { api } from "@/core/api";
import { getUsers } from "@/services/admin/users";
import type { User } from "@/types/user";
import { useAuth } from "@/context/AuthContext";
import { ChevronDownIcon } from "@/icons";
import { Link } from "@/i18n/navigation";
```

relative import ใช้ได้ภายใน feature folder เดียวกัน

ดูต่อ: [Component Guidelines](Component-Guidelines) · [Dos and Don'ts](Dos-and-Donts)
