# Roadmap and Status

> ที่มา: `README.md` (สถานะการพัฒนา) · เทียบกับ Must Have ของ [SRS](https://docs.google.com/document/d/1iNZTqeIchjKrGc6Cm_lpYVGl5y6Mp--KHQrXXUgzPa0/edit)

## ✅ มีแล้ว (MVP scaffold)

- Login + session (`localStorage`) + i18n `th` / `en`
- `/admin` overview (KPI จาก mock)
- `/admin/users` พร้อม impersonation
- `/event` shell สำหรับ `event_owner` / `sub_user`
- BFF `/api/*` ผูกข้อมูลจาก mock API (`users`, `events`, `event_users`, `roles`, `forms`, `submissions`)

## 🚧 ยังไม่อยู่ใน frontend นี้ (Must Have ของ SRS — ทำต่อ)

| ฟีเจอร์ | เกี่ยวกับ BR |
|---|---|
| Form Engine 9 types | BR-007 |
| Lifecycle Approval | BR-004 |
| Access Gate / Whitelist | BR-003 |
| Component Dashboard | — |
| PDF Report | — |
| Dynamic Masking UI | BR-008 |
| Branding / Banner | — |
| QR Code | — |
| Cookie Banner | PDPA |
| Soft Delete flows ใน UI | BR-006 |

## ข้อจำกัดที่ยังรอ backend

- **BR-001** (Active Event ทีละ 1 งานต่อ owner) จะบังคับที่ backend เมื่อมี lifecycle เต็มรูปแบบ — ตอนนี้ mock seed แค่จัดให้ owner ละ 1 event เพื่อสะท้อนการใช้งานใน UI admin
- **BR-008** masking บังคับ **ที่ API** ไม่ใช่ที่ frontend

ดูต่อ: [Product Overview](Product-Overview) · [Backend Mock API](Backend-Mock-API)
