# Add Event Admin

เมื่อ Platform Admin สร้างอีเวนต์ใหม่ เขาเลือกได้ว่าจะผูกบัญชีผู้ดูแลเดิมหรือเชิญผู้ดูแลคนใหม่ ขั้นตอนนี้อยู่ในหน้า `/admin/events/new` บน `dev` commit `b0e0296` ส่วนปุ่ม **Add Sub-User** ใน [Event Team](Event-Team) ใช้เชิญผู้ช่วยเข้าทีมของอีเวนต์ที่มีอยู่แล้ว [ฟอร์มสร้างอีเวนต์](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/admin/events/CreateEventForm.tsx#L86-L140) · [API เชิญสมาชิกทีม](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/api/event/sub-users/route.ts#L40-L57)

## กติกาและข้อมูลที่รับ

| วิธี | ข้อมูลที่ส่งเพิ่มจากชื่อและ slug | สิ่งที่ระบบตรวจและบันทึก |
| --- | --- | --- |
| ใช้บัญชีเดิม | `mode=existing`, `existingUserId` | บัญชีเป็น `event_user` สถานะ `active` ยังไม่ผูกงาน และไม่มี `removed_at` จากนั้นผูก `event_id` กับ `role_id` ใหม่ |
| เชิญบัญชีใหม่ | `mode=new`, `adminName`, `adminEmail` | ทำอีเมลเป็นตัวพิมพ์เล็ก ตัดช่องว่าง ตรวจอีเมลซ้ำกับบัญชีที่ยังอยู่ สร้างบัญชีสถานะ `invited` แล้วผูกกับอีเวนต์และ Role |

Schema ใช้ **discriminated union** โดยอ่าน `mode` เพื่อเลือกชุดฟิลด์ที่ต้องตรวจ รายชื่อบัญชีที่หน้าเสนอให้เลือกผ่านตัวกรองเดียวกับคุณสมบัติหลักของบัญชีเดิม เมื่อกดบันทึก Service อ่านบัญชีเดิมและตรวจเงื่อนไขอีกครั้ง [Schema แยกตามโหมด](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/validation/admin-events.ts#L29-L45) · [รายชื่อบัญชีที่เลือกได้](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L307-L321) · [การตรวจและสร้างบัญชี](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L389-L436)

## ลำดับงาน

```mermaid
flowchart TD
    A["เลือกผู้ดูแลใน Create Event"] --> B{"ใช้บัญชีเดิมหรือเชิญใหม่"}
    B -->|เดิม| C["ตรวจว่าบัญชี active และยังไม่มีงาน"]
    B -->|ใหม่| D["ตรวจอีเมลและสร้างบัญชี invited"]
    C --> E["สร้างอีเวนต์และ Event Admin Role แล้วผูกบัญชี"]
    D --> E
    E --> F{"เป็นบัญชีใหม่หรือไม่"}
    F -->|บัญชีเดิม| G["ตอบ 201 พร้อม impersonateUserId"]
    G --> K["หน้าเว็บลองเข้า workspace ในฐานะบัญชีเดิม"]
    F -->|บัญชีใหม่| H["พยายามส่งลิงก์ตั้งรหัสผ่าน"]
    H --> I["ตอบ 201 พร้อมผลการส่งใน inviteSent"]
    I -->|ผู้ใช้เปิดลิงก์และตั้งรหัสผ่านสำเร็จ| J["เปลี่ยนบัญชีเป็น active"]
```

ทั้งสองทางสร้าง Role ชื่อ `Event Admin` พร้อมรายการ `role_permissions` แล้วเขียน `event_id` และ `role_id` ลงในบัญชี สำหรับบัญชีเดิม หน้าเว็บใช้ `impersonateUserId` เพื่อขอเข้า workspace ในฐานะบัญชีนั้น หากไม่สำเร็จจะแจ้งเตือนและกลับหน้ารายการอีเวนต์ สำหรับบัญชีใหม่ ผล `inviteSent` บอกผลการส่งอีเมล บัญชีจะยังเป็น `invited` จนผู้ได้รับเชิญใช้ลิงก์ที่ผ่านการตรวจและบันทึกรหัสผ่านสำเร็จ [การสร้าง Role](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L344-L372) · [การผูกและส่งคำเชิญ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L497-L531) · [ทางแยกบนหน้าเว็บ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/admin/events/CreateEventForm.tsx#L103-L143) · [การตรวจคำเชิญและเปิดใช้บัญชี](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/auth/setup-password.ts#L13-L56)

## ตัวอย่างการตัดสินใจ

สมมติบัญชี `U10` เป็น event user ที่ active และมี `event_id=null` เมื่อเลือกบัญชีนี้ให้ดูแล `E2` ระบบตั้ง `U10.event_id=E2` และผูก Role ของ `E2` เมื่อเปิดหน้าสร้างงานถัดไป `U10` จะไม่อยู่ในตัวเลือก เพราะผูกกับงานแล้ว ถ้าเลือกเชิญบัญชีใหม่แทนและส่งอีเมลไม่สำเร็จ ผลการสร้างยังมีอีเวนต์และบัญชี invited พร้อม `inviteSent=false` [เงื่อนไขบัญชีที่เลือกได้](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L307-L321) · [ผลลัพธ์การสร้าง](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/events.ts#L497-L531)

อ่านต่อ [Event Creation](Event-Creation) · [Event Team](Event-Team) · [Role Permissions](Role-Permissions)
