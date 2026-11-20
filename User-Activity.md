# User Activity

เมื่อต้องการรู้ว่าใครแก้ฟอร์มและแก้เมื่อไร ผู้ดูแลเปิด Activity ในพื้นที่ Platform หรือ Event แล้วเลือกช่วงวันที่ ตั้งแต่ [PR #73](https://github.com/raksitbell/eventsurvey_platform/pull/73) ทั้งสองพื้นที่อ่านรายการ `audit_logs` จาก Mock API ผ่าน BFF หน้านี้อ้างอิง `main@efdb0e5` ระบบต้นแบบแบบ fixture อยู่ในประวัติ [PR #68](https://github.com/raksitbell/eventsurvey_platform/pull/68)

## ใครเห็นอะไร

| พื้นที่ | การตัดสินใจของเซิร์ฟเวอร์ |
| --- | --- |
| `/admin/activity` | ตรวจ admin session และสิทธิ์ `view_platform_activity` ก่อนรับตัวกรองอีเวนต์ ประเภทบัญชี ผู้ดำเนินการ และช่วงวันที่ แล้วเลือกการเปิดเผยข้อมูลส่วนบุคคลตามสิทธิ์ผู้ดู |
| `/event/activity` | สำหรับบัญชีอีเวนต์ เซิร์ฟเวอร์อ่านอีเวนต์ที่บัญชีสังกัดและตรวจ `canViewActivity` บัญชีที่ขาดสิทธิ์ได้รับ `403` ในโหมดที่ Platform Admin เข้าตรวจอีเวนต์ ระบบใช้ขอบเขตอีเวนต์ที่ตรวจ |

[สิทธิ์และตัวกรองฝั่ง Platform](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/app/api/admin/activity/route.ts#L17-L48) · [สิทธิ์และขอบเขตฝั่ง Event](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/activity.ts#L18-L71)

## จากการแก้ไขถึงรายการบนหน้าจอ

```mermaid
flowchart TD
    A["เปิดหน้า User Activity"] --> B{"ผ่านสิทธิ์ของพื้นที่หรือไม่"}
    B -->|ไม่ผ่าน| X["ปฏิเสธคำขอ"]
    B -->|ผ่าน| C["อ่าน audit_logs และข้อมูลชื่อจาก Mock API"]
    C --> D["กรองตามขอบเขตและเรียงเวลาล่าสุดก่อน"]
    D --> E["จัดข้อมูลส่วนบุคคลตามสิทธิ์ผู้ดู"]
    E --> F["แสดงรายการและยอดสรุป"]
```

ตัวอย่างเช่น หลังบันทึกการแก้ฟอร์ม service ส่งชื่อการกระทำ รหัสผู้ดำเนินการ รหัสอีเวนต์ ทรัพยากร เวลา และคำอธิบายสองภาษาไปยัง `writeAuditLog` หากเขียน audit ไม่สำเร็จ ระบบบันทึก error และปล่อยให้การทำงานหลักดำเนินต่อ ดังนั้นช่องว่างในประวัติอาจเกิดจากการเขียน log ล้มเหลว [จุดบันทึกกิจกรรมฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/forms.ts#L1615-L1636) · [เขียน audit log](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/audit/write.ts#L28-L50)

เมื่อขอรายการ service ประกอบข้อมูลจาก `audit_logs`, `users`, `events` และ `event_translations` กรองก่อนเรียงตาม `occurred_at` จากใหม่ไปเก่า แล้วแปลงเป็นรายการที่มีชื่ออีเวนต์ ชื่อผู้ดำเนินการ action, module และคำอธิบายตามภาษา เมื่อต้องปกปิดข้อมูล เซิร์ฟเวอร์จัดรูปชื่อ อีเมล และ metadata ก่อนคืนผล [ตัวกรองและการเรียง](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/admin/activity.ts#L168-L217) · [การประกอบรายการตามสิทธิ์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/admin/activity.ts#L138-L165)

ยอดสรุปมาจากข้อมูลของ API หลังใช้ตัวกรองฝั่งเซิร์ฟเวอร์ ส่วนคำค้นบนหน้าจอกรองตารางในเบราว์เซอร์ เมื่อเปิดโปรไฟล์จากพื้นที่ Event รายชื่อสมาชิกภาพและอีเวนต์จะแสดงเฉพาะอีเวนต์นั้น [ยอดสรุป](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/admin/activity.ts#L220-L245) · [ค้นในหน้าจอ Event](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/activity/EventActivityPanel.tsx#L129-L153) · [ขอบเขตโปรไฟล์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/activity.ts#L97-L119) · [ชุดทดสอบสิทธิ์และโปรไฟล์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/tests/activity.test.cjs#L595-L672)

อ่านต่อ [Platform Overview](Platform-Overview) · [Event Team](Event-Team) · [Role Permissions](Role-Permissions)
