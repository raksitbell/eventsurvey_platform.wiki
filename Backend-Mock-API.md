# Backend / Mock API

> ที่มา: `README.md`

เอกสารและ seed อยู่ที่โปรเจกต์ **`event_mock_api`** (แยกรีโป)

- เอกสารหลัก: `BACKEND_TECHNICAL_DOCUMENTATION.md`
- Deployed base URL: **https://eventmockapi.vercel.app**

## Resources ที่ frontend ใช้

| Resource | ใช้ที่ |
|---|---|
| `users` | login, admin users table, impersonation, KPIs |
| `events` | admin users table, KPIs, event workspace |
| `event_users` | ผูก user ↔ event (admin users table) |
| `roles` | custom role ของ `sub_user` |
| `forms` | KPIs (registration / survey) |
| `submissions` | KPIs (ยอดตอบแบบสอบถาม) |

ดูว่า route ไหน join resource ไหนได้ที่ [BFF and Data Binding](BFF-and-Data-Binding)

## หมายเหตุเรื่อง seed

Mock seed ปัจจุบันจัดให้ owner ละ 1 event (และ `sub_user` อยู่ event เดียว) เพื่อสะท้อนการใช้งานจริงใน UI admin
ข้อจำกัด Active Concurrent ตาม **BR-001** จะบังคับที่ backend เมื่อมี lifecycle เต็มรูปแบบ — ดู [Product Overview](Product-Overview)

## การ masking

ตาม **BR-008** การ mask ข้อมูล Sensitive บังคับ **ที่ API** — frontend ไม่ควรถือข้อมูลดิบแล้วมา mask เอง
Dynamic Masking UI ยังไม่อยู่ใน frontend นี้ — ดู [Roadmap and Status](Roadmap-and-Status)
