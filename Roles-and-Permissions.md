# Roles and Permissions

> ที่มา: `README.md` (Roles), `AGENTS.md` (Auth & permissions)

## Roles ตาม SRS (IAM RBAC)

| Role | สิทธิ์หลัก |
|---|---|
| `participant` | ดู Event, ลงทะเบียน, ตอบ Survey (ตาม Public/Private) |
| `event_owner` | จัดการ Sub-User, Event, Survey, Dashboard |
| `sub_user` | สิทธิ์ตาม Custom Role ที่ Owner กำหนด (เข้าถึง/ดู/สร้าง/แก้ไข + Approver & Publisher) |
| `super_admin` | จัดการ Owner และระบบทั้งหมด รวมสิทธิ์ Sensitive Data |

## การเข้าถึงในพอร์ทัลปัจจุบัน

| Path | Role | หมายเหตุ |
|---|---|---|
| `/login` | guest | หน้าเข้าสู่ระบบ |
| `/admin` | `super_admin` | Platform overview |
| `/admin/users` | `super_admin` | จัดการ / สวมสิทธิ์ผู้ใช้ |
| `/event` | `event_owner`, `sub_user` | พื้นที่อีเวนต์ |

สรุปเป็นมุม area:

| Role | Access |
|---|---|
| `super_admin` | `/admin/*` เท่านั้น (ยกเว้นตอน impersonate) |
| `event_owner` | `/event/*` |
| `sub_user` | `/event/*` |
| `participant` | ถูกบล็อกจากการ login เข้าพอร์ทัล |

- `participant` เข้าพอร์ทัลนี้ไม่ได้ (จะใช้หน้าสาธารณะภายหลัง)
- `super_admin` เข้า `/event` ได้ **ผ่านการสวมสิทธิ์ (impersonation)** จาก `/admin/users`

## กลไกฝั่งโค้ด

| เรื่อง | ที่อยู่ |
|---|---|
| Login | `core/auth/service.ts` → `POST /api/auth/login` (BFF → mock `GET /users?...`) |
| Session | `localStorage` ผ่าน `core/auth/session.ts` |
| Impersonation | เฉพาะ `super_admin` จาก `/admin/users`; effective user เข้า `/event` |
| Route guards | `components/auth/AuthGuard.tsx` + `AuthContext` |
| Middleware area match | `src/proxy.ts` |

## กับดักที่ต้องรู้

- **Wrong-area navigation** → ต้อง render `ErrorPage` 403 **in place** ภายใน `AuthGuard` ห้าม soft-navigate (จะค้างที่ `Loading...`)
- **Auth transitions** (login / logout / impersonate / stop) ใช้ `softGo()` / `router.replace()` จาก `AuthContext` ซึ่งจะกลั้น UI ไว้จนหน้าเป้าหมาย render เสร็จ — **ไม่มี** `hardRedirect()`
- Guarded areas ใน `src/proxy.ts` ต้อง match ด้วย `isArea()` (exact segment) **ห้าม** `startsWith()` เพราะ prefix match จะกลืน `/events`, `/administrator`, `/eventual` ที่ควรตกไปที่ catch-all

ดูเพิ่ม: [Dos and Don'ts](Dos-and-Donts)
