# Database Schema (DBML)

> ที่มา: [`schema.dbml`](https://github.com/raksitbell/eventsurvey_platform/blob/dev/schema.dbml)

Schema นี้เป็น **Logical Data Model** ของ Event & Survey Management Platform ใช้สื่อสารความสัมพันธ์ของข้อมูล ออกแบบ Mock API ในอนาคต และเป็นจุดอ้างอิงก่อนสร้างฐานข้อมูลจริง ไม่ใช่ Database Migration และยังไม่ใช่สัญญา API ของ Frontend ปัจจุบัน

- **ดู Diagram แบบ Public:** [dbdiagram.io](https://dbdiagram.io/d/eventsurvey_platform-system-diagram-6ad97841f65bbc60f6fafa5d)
- **ไฟล์ต้นทาง:** [`schema.dbml`](https://github.com/raksitbell/eventsurvey_platform/blob/dev/schema.dbml)

## ภาพรวมความสัมพันธ์

```text
User → Role → Role Permission

Event → Event Translation
      → Form → Field → Field Translation / Option → Option Translation
             → Registration Setting → Whitelist Entry
             → Submission → Answer → Selected Option
      → Dashboard Layout → Dashboard Widget
      → Approval / Trash / Hard Delete Request / Audit Log
```

## หลักการสำคัญ

- Platform Admin เป็นผู้ใช้ระดับระบบ ส่วน Event User อยู่ได้เพียงหนึ่ง Event ต่อหนึ่งบัญชี
- Permission ไม่เก็บซ้ำใน User แต่กำหนดผ่าน Role และ `role_permissions`
- Event หนึ่งมี Registration Form และ Survey Form ได้อย่างละไม่เกินหนึ่งชุด
- Participant ไม่มี User Account
- เนื้อหา Event และ Form รองรับหลายภาษา โดยใช้ Translation Table
- Dashboard เก็บเฉพาะ Layout และ Widget; ค่าที่แสดงคำนวณจาก Form Submission และ Answer ที่ยังใช้งานอยู่
- การลบแบบ Soft Delete, การขอ Hard Delete และ Audit แยกออกจากข้อมูลธุรกิจหลัก

## ตารางและหน้าที่

### 1. ผู้ใช้และสิทธิ์

| ตาราง | หน้าที่ | ความสัมพันธ์หลัก |
|---|---|---|
| `users` | บัญชีผู้ดูแล, ขอบเขต Platform/Event และ Role ที่ได้รับ | อยู่ใน Event หนึ่งรายการ และอ้างถึง `roles` |
| `roles` | ชุดสิทธิ์ที่ตั้งชื่อได้ภายใน Event เช่น Event Admin หรือ Registration Staff | เป็นของ Event หนึ่งรายการ |
| `role_permissions` | Permission 7 กลุ่มของแต่ละ Role | หนึ่ง Role มีได้หลาย Permission |

Permission 7 กลุ่มคือ `manage_dashboard`, `manage_event`, `manage_registration_form`, `manage_survey_form`, `manage_sub_user`, `approve` และ `view_unmasked_pii`

### 2. Event และหลายภาษา

| ตาราง | หน้าที่ | ความสัมพันธ์หลัก |
|---|---|---|
| `events` | ข้อมูลหลักของ Event, Slug, สถานะ, เวลา, เขตเวลา และ Banner | หนึ่ง Event มี Form, ภาษา, Dashboard และข้อมูลกำกับอื่น ๆ |
| `event_translations` | ชื่อ รายละเอียด สถานที่ และที่อยู่ของ Event ในแต่ละภาษา | หลายภาษา ต่อ Event หนึ่งรายการ |

`events.slug` ต้องไม่ซ้ำกัน และเนื้อหาหลัง Publish แก้ไขไม่ได้ตามกฎของระบบ

### 3. Form Builder

| ตาราง | หน้าที่ | ความสัมพันธ์หลัก |
|---|---|---|
| `forms` | Registration Form หรือ Survey Form พร้อมสถานะและช่วงเปิดรับ | เป็นของ Event หนึ่งรายการ |
| `form_translations` | ชื่อและคำอธิบาย Form ในแต่ละภาษา | หลายภาษา ต่อ Form หนึ่งรายการ |
| `form_fields` | โครงสร้างคำถาม เช่น Text, Radio, Date หรือ Rating | เป็นของ Form หนึ่งรายการ |
| `field_translations` | ป้ายชื่อและ Placeholder ของคำถามในแต่ละภาษา | หลายภาษา ต่อ Field หนึ่งรายการ |
| `field_options` | ตัวเลือกของ Radio, Checkbox หรือ Dropdown | เป็นของ Field หนึ่งรายการ |
| `field_option_translations` | ชื่อตัวเลือกในแต่ละภาษา | หลายภาษา ต่อ Option หนึ่งรายการ |
| `registration_settings` | Capacity, Whitelist และ Unique Field ของ Registration Form | มีได้เฉพาะ Registration Form |

คำตอบที่มีค่า Sensitive ถูกระบุจาก `form_fields.contains_pii` และการดูข้อมูลแบบไม่ปกปิดต้องมี `view_unmasked_pii`

### 4. Whitelist

| ตาราง | หน้าที่ | ความสัมพันธ์หลัก |
|---|---|---|
| `whitelist_entries` | ค่า Unique Field ที่ได้รับอนุญาตให้ลงทะเบียน | เป็นของ Registration Form หนึ่งรายการ |

ไฟล์ Import เป็นข้อมูลชั่วคราวและไม่เก็บใน Schema รายการ Whitelist ที่ใช้แล้วคงไว้เพื่อรักษาความสัมพันธ์กับ Registration

### 5. Submission และคำตอบ

| ตาราง | หน้าที่ | ความสัมพันธ์หลัก |
|---|---|---|
| `form_submissions` | หัวรายการคำตอบร่วมของ Registration และ Survey | เป็นของ Form หนึ่งรายการ |
| `registrations` | ข้อมูลเฉพาะของ Registration เช่น Confirmation Code และ Whitelist Entry | ต่อกับ Submission แบบหนึ่งต่อหนึ่ง |
| `submission_answers` | คำตอบราย Field ในรูปแบบข้อมูลที่เหมาะกับชนิดคำถาม | เป็นของ Submission หนึ่งรายการ |
| `answer_option_selections` | ตัวเลือกที่ถูกเลือกของ Radio, Dropdown และ Checkbox | เป็นของ Answer หนึ่งรายการ |

Survey ไม่มีตารางย่อยเฉพาะ เพราะระบุได้จาก `forms.type = survey`

### 6. Dashboard

| ตาราง | หน้าที่ | ความสัมพันธ์หลัก |
|---|---|---|
| `dashboard_layouts` | โครงสร้าง Dashboard หนึ่งชุดต่อ Event | เป็นของ Event หนึ่งรายการ |
| `dashboard_widgets` | Widget แบบ Number, Comparison หรือ Chart | อยู่ใน Layout หนึ่งรายการ |

Widget อ้าง Form หรือ Field ได้ตามต้องการ และเก็บเฉพาะชนิด การคำนวณ การเปรียบเทียบ และลำดับการแสดงผล ไม่เก็บผลรวมคำตอบซ้ำใน `dashboard_data`

### 7. Approval, Trash และ Audit

| ตาราง | หน้าที่ | ความสัมพันธ์หลัก |
|---|---|---|
| `approval_requests` | คำขออนุมัติ Event หรือ Form | เป็นของ Event และเป้าหมายหนึ่งรายการ |
| `trash_items` | รายการที่ถูก Soft Delete พร้อมข้อมูลการ Restore | เป็นของ Event หนึ่งรายการ |
| `hard_delete_requests` | คำขอลบถาวรที่ Platform Admin ต้องอนุมัติ | เป็นของ Event และ Resource หนึ่งรายการ |
| `audit_logs` | หลักฐานการทำรายการโดยไม่คัดลอกคำตอบหรือ PII | อาจผูกกับ Event, ผู้ใช้ และ Resource |

## วิธีใช้งาน

1. เปิด [Public Diagram](https://dbdiagram.io/d/eventsurvey_platform-system-diagram-6ad97841f65bbc60f6fafa5d) เพื่อดูความสัมพันธ์ทั้งหมด
2. แก้ `schema.dbml` เมื่อมีการเปลี่ยนแปลง Requirement ด้านข้อมูล
3. Import เนื้อหา DBML ไปยัง dbdiagram.io เพื่อทบทวน Diagram ก่อนนำไปสร้าง API หรือฐานข้อมูลจริง
4. อัปเดตหน้านี้เมื่อมีการเพิ่ม/ลบตาราง หรือเปลี่ยนกฎความสัมพันธ์

## ข้อจำกัดของเวอร์ชันปัจจุบัน

- Frontend ปัจจุบันยังใช้ json-server และ Mock Data
- DBML นี้ยังไม่ใช่ Database Migration หรือ Production Security Design
- Mock API, TypeScript Types และ Permission Check ต้องปรับให้ตรงกับ Role-based Permission Model ก่อนใช้งานจริง
