# Event Creation

Platform Admin สร้างอีเวนต์จาก `/admin/events/new` โดยกรอกชื่อและ slug แล้วเลือก Event Admin ตัวอย่างนี้อิง `dev` commit `b0e0296` เมื่อสร้างสำเร็จจะได้อีเวนต์สถานะ `draft` ให้ผู้ดูแลไปตั้งค่ารายละเอียดต่อ [หน้าสร้างอีเวนต์](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28admin%29/admin/events/new/page.tsx#L1-L17) · [ข้อมูลเริ่มต้นของอีเวนต์](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L438-L460)

## กติกา

- ต้องมีชื่อไทยหรืออังกฤษอย่างน้อยหนึ่งภาษา slug ใช้อักษรเล็กภาษาอังกฤษและตัวเลข คั่นด้วยขีดกลางได้ และต้องไม่ซ้ำ
- `mode=existing` ต้องส่ง ID ของบัญชี event user ที่ active และยังไม่มีอีเวนต์ ส่วน `mode=new` ต้องส่งชื่อกับอีเมลที่ใช้เชิญ
- ถ้ามีชื่อเพียงภาษาเดียว ระบบเลือกภาษานั้นเป็นค่าเริ่มต้น ถ้ามีทั้งสองภาษา ระบบใช้ภาษาที่ BFF เลือกจากคำขอ

[Zod schema](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/validation/admin-events.ts#L3-L45) · [ตรวจ slug และอีเมล](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L323-L342) · [ตรวจบัญชีและเลือกภาษา](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L380-L441)

## ลำดับงานบน dev

```mermaid
flowchart TD
    A["ส่งฟอร์ม Create Event"] --> B{"BFF ตรวจ session และข้อมูล"}
    B -->|ไม่ผ่าน| C["ตอบข้อผิดพลาด"]
    B -->|ผ่าน| D{"slug และเงื่อนไขบัญชีผ่านหรือไม่?"}
    D -->|ไม่ผ่าน| C
    D -->|ผ่าน| E["ใช้บัญชีเดิมหรือสร้างบัญชี invited แล้วสร้าง Draft"]
    E --> F["บันทึกคำแปลที่กรอก"]
    F --> G["สร้าง Event Admin Role และรายการสิทธิ์"]
    G --> H["ผูก event_id และ role_id กับบัญชี"]
    H --> I["ลองส่งอีเมลเฉพาะโหมดบัญชีใหม่"]
    I --> J["ตอบ 201 พร้อม Event และผลส่งคำเชิญ"]
```

BFF ตอบ `400` เมื่อ JSON หรือข้อมูลไม่ผ่านการตรวจ ตัวอย่างข้อผิดพลาดจาก Service คือ `404` เมื่ออ่านบัญชีเดิมไม่สำเร็จ และ `409` เมื่อ slug หรืออีเมลซ้ำ หรือบัญชีเดิมไม่เข้าเงื่อนไข หากสร้างสำเร็จแต่ส่งอีเมลไม่สำเร็จ ผลสร้างยังตอบ `201` พร้อม `inviteSent=false` เพราะอีเวนต์กับบัญชีถูกบันทึกแล้ว [API](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/admin/events/route.ts#L49-L87) · [การตรวจ slug และอีเมล](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L323-L342) · [การตรวจบัญชีเดิม](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L389-L406) · [ผลการส่งคำเชิญ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L497-L531)

## โครงสร้างข้อมูล

| Resource | สิ่งที่บันทึก |
| --- | --- |
| `events` | `id`, `slug`, `status=draft`, `default_locale` |
| `event_translations` | `event_id`, `locale_code`, `display_order`, ชื่อที่กรอก |
| `roles` และ `role_permissions` | บทบาทที่ผูกกับ Event และรายการสิทธิ์ที่ผูกกับ Role |
| `users` | `event_id` และ `role_id` ที่บอกว่าบัญชีดูแลงานใดด้วยบทบาทใด |

[การเขียน Event และคำแปล](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L443-L494) · [การสร้าง Role และสิทธิ์](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L344-L372) · [การผูกบัญชี](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L497-L505)

## วิธีทำงานเมื่อบันทึกหลายขั้น

สมมติสร้าง `river-workshop` ด้วยชื่อไทยอย่างเดียวและเลือกบัญชีเดิม ผลที่คาดบน `dev` คือ Draft หนึ่งรายการ คำแปลไทยหนึ่งรายการ `default_locale=th` และบัญชีเดิมอ้างถึง Event กับ Role ใหม่ การเรียก Mock API แต่ละจุดบันทึกตามลำดับ หากคำขอช่วงหลังล้มเหลว แถวที่เขียนสำเร็จก่อนหน้านั้นอาจค้างอยู่ [ลำดับการเขียนบน dev](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L438-L505)

Local commit `f8c988fd68b83a77420a7d124560480a1fc1abd3` เพิ่ม **compensating actions** หรือการชดเชยด้วยคำสั่งย้อนกลับ ในโหมดเชิญใหม่ เวอร์ชันนี้สร้าง Event และ Role ก่อน แล้วบันทึกบัญชี `invited` พร้อมการผูก Event และ Role ในคำขอเดียว บริการจด ID ก่อนส่งคำขอสร้างและไล่ลบจากรายการหลังสุดเมื่อย้อนกลับได้ ถ้าการผูกบัญชีเดิมตอบผิดพลาด ระบบอ่านบัญชีซ้ำและถือว่าการผูกสำเร็จเมื่อพบทั้ง Event ID และ Role ID ที่คาดไว้ หากบัญชีอาจยังอ้างถึงอีเวนต์ ระบบจะเก็บข้อมูลอีเวนต์ไว้ หลักฐานในเครื่อง `src/services/admin/events.ts:378–417` และ `src/services/admin/events.ts:469–531` ที่ commit ข้างต้น

อ่านต่อ [Add Event Admin](Add-Event-Admin) · [Event Setup](Event-Setup) · [Schema Guide](Schema-DBML)
