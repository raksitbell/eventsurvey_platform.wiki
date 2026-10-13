# Product Overview

> ที่มา: `README.md` · [SRS v1.0.0](https://docs.google.com/document/d/1iNZTqeIchjKrGc6Cm_lpYVGl5y6Mp--KHQrXXUgzPa0/edit)

แอปสำหรับสร้างและบริหารอีเวนต์ การลงทะเบียน และการตอบแบบสอบถาม พร้อม Dashboard สรุปผลและส่งออกรายงาน

## ขอบเขตระบบ (จาก SRS)

ระบบรองรับ:

- อีเวนต์แบบ **Public / Private**
- **Form Engine** (registration / survey)
- **Branding** ของอีเวนต์
- **Fine-Grained RBAC** รวม Sub-User และ Approver & Publisher
- **Dynamic Masking** ของข้อมูล Sensitive
- **Soft Delete / PDPA**
- **Access Gate** สำหรับ Private Event ที่ผูกกับ Whitelist

## วัตถุประสงค์หลัก

1. ให้ **Event Owner** จัดการอีเวนต์และแบบสอบถามได้จากระบบเดียว
2. ให้ **Participant** ดู Event ลงทะเบียน และตอบ Survey ตามสิทธิ์
3. ให้ผู้จัดงานดูสรุปและออกรายงานได้

## Business Rules

| ID | สรุป |
|---|---|
| **BR-001** | Event Owner มี **Active Event** (Published และอยู่ในช่วง Start–End) ได้ทีละ 1 งาน |
| **BR-003** | Private Event ต้องผ่าน Access Gate / Whitelist |
| **BR-004** | Publish Event ได้เมื่อไม่มีฟอร์ม หรือฟอร์มทั้งหมด Approved (รองรับ Self-approve / Force Approve + Audit) |
| **BR-005** | แต่ละ Event มี Registration / Survey ได้ไม่เกินอย่างละ 1 (หรือไม่มีเลย / มีอย่างใดอย่างหนึ่ง) |
| **BR-006 – BR-009** | Soft Delete, Form Engine inputs, Sensitive Masking ที่ API, Audit Log |

> **หมายเหตุเรื่อง mock seed:** seed ปัจจุบันจัดให้ owner ละ 1 event (และ `sub_user` อยู่ event เดียว) เพื่อสะท้อนการใช้งานจริงใน UI admin
> ข้อจำกัด Active Concurrent ตาม **BR-001** จะบังคับที่ backend เมื่อมี lifecycle เต็มรูปแบบ

## ดูต่อ

- [Roles and Permissions](Roles-and-Permissions) — การแปล RBAC ของ SRS มาเป็น path จริง
- [Roadmap and Status](Roadmap-and-Status) — ฟีเจอร์ Must Have ที่ยังไม่ลงใน frontend นี้
