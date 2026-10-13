# BFF and Data Binding

> ที่มา: `AGENTS.md` (BFF / data binding)

Frontend ไม่ยิงตรงไป mock API — จะเรียก **BFF routes ของตัวเองใต้ `/api/*`** แล้ว Route Handler ไป fetch + bind ข้อมูลจาก mock resources

```
Browser ──(api จาก @/core/api)──▶ /api/*  ──(mockApi)──▶ mock JSON Server
                                    │
                                    └─▶ src/services/<area>/*.ts  ← data binding อยู่ที่นี่
```

## ตารางเส้นทาง

| App route | Service | Mock resources joined | Purpose |
|---|---|---|---|
| `POST /api/auth/login` | `services/auth/login.ts` | `users` | Portal login |
| `GET /api/admin/users` | `services/admin/users.ts` | `users` + `events` + `event_users` + `roles` | Admin users table |
| `GET /api/admin/users/[id]` | `services/admin/users.ts` | `users` | Impersonation payload |
| `GET /api/admin/overview` | `services/admin/overview.ts` | `users` + `events` + `forms` + `submissions` | Platform KPIs |
| `GET /api/event/workspace` | `services/event/workspace.ts` | event ปัจจุบันของ owner/sub_user | Event workspace |

## กฎ

- `services/` และ `types/` เป็น **peer** กันใต้ `src/` แยกตาม area/page (`admin/users`, `admin/overview`, `auth/login`)
- import จาก path ไฟล์ตรง ๆ (เช่น `@/services/admin/users`, `@/types/admin/users`) — **ห้ามเพิ่ม barrel `index.ts`** ที่ re-export ทุกอย่าง
- Data binding อยู่ใน `src/services/<area>/*.ts` **ไม่ใช่** ใน `core/`, `app/api/`, หรือ React components
- Route handlers ทำแค่ **เรียก service + คืน JSON**
- Browser ใช้ `api` จาก `@/core/api` → ชี้ `/api/...` เท่านั้น
- Server services ใช้ `mockApi` → ชี้ mock JSON Server
- **ห้าม nest `services/` ใต้ `app/api/`**

## Environment

| ตัวแปร | ใช้ที่ |
|---|---|
| `MOCK_API_BASE_URL` | server (หลัก) |
| `NEXT_PUBLIC_API_BASE_URL` | fallback |

ดูต่อ: [Backend Mock API](Backend-Mock-API)
