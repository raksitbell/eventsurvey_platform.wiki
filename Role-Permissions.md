# Role Permissions

สมมติผู้ช่วยงานสัมมนามีหน้าที่แก้แบบลงทะเบียน ดูแบบสอบถาม และไม่มีสิทธิ์ส่งออกคำตอบ การกำหนดขอบเขตผ่านบทบาทแบบนี้เรียกว่า **Role-Based Access Control (RBAC)** หน้านี้อ้างสาขา `feature/event-setup` commit `e38704a` ซึ่งมีเมทริกซ์สิทธิ์ของทีมและตัวอย่างการตรวจสิทธิ์ที่ BFF [ชนิดข้อมูลเมทริกซ์สิทธิ์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/types/event/permissions.ts#L3-L26) · [ตัวตรวจสิทธิ์ของฟอร์มและ Event](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/auth/api-guard.ts#L90-L140)

## ระดับในเมทริกซ์และสิทธิ์ของ API

| ระดับในเมทริกซ์ | ความหมาย |
| --- | --- |
| `restricted` | จำกัดการเข้าถึงโมดูล |
| `view_only` | ระดับอ่านอย่างเดียวในเมทริกซ์ โดยแต่ละ API ตรวจสิทธิ์ตามกติกาของเส้นทางนั้น |
| `can_edit` | ดูและแก้ไขได้เมื่อผ่านเงื่อนไขของ API ที่เรียก |

เมทริกซ์มีระดับสำหรับ Event, Registration, Survey และ Dashboard กับตัวเลือกดูคำตอบ จัดการคำตอบ และส่งออก เมื่ออ่านเมทริกซ์จากบทบาทที่กำหนดเอง การจัดการคำตอบต้องเปิดดูคำตอบด้วย บริการรายงานกำหนดสิทธิ์ส่งออกจากทั้ง `canViewSubmissions` และ `canExport` [การอ่านเมทริกซ์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/auth/event-permissions.ts#L39-L69) · [ขอบเขตรายงาน](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/dashboard-access.ts#L45-L58)

ใน commit นี้ API รายการและรายละเอียดฟอร์มยังต้องมีรหัสจัดการฟอร์มตามประเภท แม้เมทริกซ์ระบุ `view_only` การเปิด Dashboard ต้องมี `manage_dashboard` และสถานะอีเวนต์ที่ Dashboard รองรับ [API รายการฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/api/event/forms/route.ts#L17-L45) · [API รายละเอียดฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/api/event/forms/%5Bid%5D/route.ts#L49-L67) · [กติกาเข้า Dashboard](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/dashboard-policy.ts#L3-L15)

## ลำดับตรวจสิทธิ์เมื่อสร้างฟอร์ม

```mermaid
flowchart TD
    A["ส่งคำขอสร้าง Form"] --> B{"ตรวจ session และตัวตน"}
    B -->|ไม่ผ่าน| X["ปฏิเสธคำขอ"]
    B -->|ผ่าน| C{"JSON และข้อมูลฟอร์มผ่านการตรวจ?"}
    C -->|ไม่ผ่าน| Y["ตอบ 400"]
    C -->|ผ่าน| D{"บัญชี active และอยู่ในอีเวนต์ที่ขอ?"}
    D -->|ไม่ใช่| X
    D -->|ใช่| E{"Role มี permission code สำหรับฟอร์มหรือไม่"}
    E -->|ไม่มี| X
    E -->|มี| F["เรียก Service เพื่อสร้างฟอร์ม"]
```

ช่วงตรวจ session จะอ่านบัญชีปัจจุบันของผู้กระทำจริง ถ้าเป็นการ impersonate ระบบตรวจสิทธิ์ `impersonate_event_user` ของผู้กระทำจริงและบัญชีที่ใช้งานแทนด้วย จากนั้น API แต่ละเส้นทางตรวจสิทธิ์ตามงานที่จะทำ เช่น API สร้างฟอร์มเลือก permission code จากประเภท Registration หรือ Survey [การตรวจ session และ impersonation](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/auth/api-guard.ts#L16-L49) · [API สร้างฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/api/event/forms/route.ts#L58-L84)

## โครงสร้างข้อมูลและการแปลงสิทธิ์

`users.role_id` ชี้ไปยัง `roles.id` และ `role_permissions.role_id` รวม permission codes ของแต่ละบทบาท ชื่อบทบาทที่แสดงบนหน้าจอใช้สื่อความหมายกับผู้ใช้ ส่วนการจำแนก `event_owner` ใน Portal อาศัย `manage_sub_user` ของบัญชี event user ที่ผูกอีเวนต์แล้ว [Schema Guide](Schema-DBML) · [การจำแนกบทบาทใน Portal](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/mock/map-user.ts#L9-L18)

เมทริกซ์แบบละเอียดเก็บเป็น JSON ในคำอธิบาย Role ของ Mock API และระดับ `can_edit` ของแต่ละโมดูลแปลงเป็น permission code เช่น `manage_registration_form` เมื่ออ่านเมทริกซ์ ถ้าบทบาทมี `manage_sub_user` ระบบใช้ชุดสิทธิ์ผู้ดูแล ถ้าอ่าน JSON ที่รองรับไม่ได้ ระบบอ่านค่าจาก permission codes ที่มีอยู่ [การเขียนและอ่านเมทริกซ์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/auth/event-permissions.ts#L27-L90) · [การแปลงเมทริกซ์เป็น codes](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/auth/event-permissions.ts#L98-L120)

ตัวอย่างสมมติ `U2` อยู่ในงาน `E1` และกำหนด `registrationForm=can_edit`, `surveyForm=view_only` เมทริกซ์นี้ให้ code สำหรับสร้าง Registration แต่ไม่ให้ code สำหรับสร้าง Survey สำหรับคำขอ Registration ของอีเวนต์ `E2` Guard จะปฏิเสธตั้งแต่ตรวจขอบเขตอีเวนต์ [การแปลงสิทธิ์และการตรวจขอบเขต](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/auth/event-permissions.ts#L102-L120) · [การตรวจบัญชีและ Role](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/auth/api-guard.ts#L90-L140)

อ่านต่อ [Event Team](Event-Team) · [Registration Builder](Registration-Builder) · [Survey Builder](Survey-Builder) · [Submission Data](Submission-Data)
