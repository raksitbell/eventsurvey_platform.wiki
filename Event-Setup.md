# Event Setup

เจ้าของอีเวนต์เปิด `/event/details` เพื่อกำหนดรายละเอียดงาน เลือกว่าจะเปิดฟอร์มใด และตรวจสิ่งที่ผู้เข้าร่วมจะเห็น ขั้นตอนนี้อ้างอิงสาขา `feature/event-setup` ที่ commit `e38704a` การกด Publish สำเร็จในหน้านี้สร้างสำเนาการตั้งค่าในเบราว์เซอร์ ส่วนสถานะอีเวนต์ของเซิร์ฟเวอร์ยังมาจาก workspace API [ขั้นตอน Publish](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/setup/EventPublishPanel.tsx#L79-L145) · [การนำข้อมูลในเครื่องมาประกอบ workspace](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/workspace.ts#L15-L38)

## Logic

การตั้งค่าสิทธิ์เข้าถึงอีเวนต์ (`isPrivate`) และการตั้งค่าผู้มีสิทธิ์ตอบ Survey (`surveyAccess`) เป็นคนละฟิลด์ ฟังก์ชัน `normalizeEventAccess()` ประเมินเฉพาะฟอร์มที่เปิดและวิธีเข้าถึง Survey ตามกติกานี้ [ฟังก์ชัน normalizeEventAccess](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/access.ts#L1-L15) · [โครง Draft](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/draft.ts#L27-L56)

| Registration | Survey | ค่า `surveyAccess` หลังปรับ |
| --- | --- | --- |
| เปิดหรือปิด | ปิด | `null` |
| ปิด | เปิด | `public` หรือ Direct |
| เปิด | เปิด | `registered_only` ถ้าเลือกให้ลงทะเบียนก่อน กรณีอื่นเป็น `public` |

ขั้น Publish ตรวจชื่องานและสถานที่ของทุกภาษาที่ตั้งไว้ ตรวจเวลาจบให้มากกว่าเวลาเริ่ม และตรวจนิยามฟอร์มเฉพาะฟอร์มที่เปิดใช้ ถ้าเปิด Survey ต้องระบุเวลาเปิดและปิดตามลำดับ และเวลาปิดต้องไม่ก่อนเวลาจบงาน ความจุถ้าระบุต้องเป็นจำนวนเต็มบวก ระบบใช้ความจุ Survey แยกเฉพาะโหมด Direct ส่วน Private และ Survey ที่ต้องลงทะเบียนก่อนมีเงื่อนไข Unique Field เพิ่มเติม สำหรับ Private ตัวตรวจยังคืนปัญหา `whitelist` เพราะ CSV Whitelist ในเบราว์เซอร์ยังรอเชื่อมกับการตรวจสิทธิ์ลงทะเบียน [ตัวตรวจข้อกำหนดก่อน Publish](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/publication.ts#L251-L347)

## Flow

```mermaid
flowchart TD
    Details["Details"] -->|บันทึกสำเร็จ| Branding["Branding"]
    Branding -->|บันทึกสำเร็จ| Forms["Form Setup"]
    Forms -->|บันทึกสำเร็จ| Review["Preview & Publish"]
    Review -->|เจ้าของกด Publish| Prepare["บันทึก Draft และ Branding แล้วตรวจข้อมูล"]
    Prepare -->|ล้มเหลวหรือข้อมูลไม่พร้อม| Error["แสดงข้อผิดพลาด"]
    Prepare -->|ผ่าน| Confirm["ขอให้เจ้าของยืนยัน"]
    Confirm -->|ยกเลิก| Review
    Confirm -->|ยืนยัน| Save["เขียน snapshot"]
    Save -->|ล้มเหลว| Error
    Save -->|สำเร็จ| QR["แสดงผลสำเร็จแล้วเปิดหน้า QR"]
```

Form Setup อ่านข้อมูลสรุปจาก BFF และเปิด Builder ของฟอร์มที่ได้รับอนุญาต การเปลี่ยนหน้าใช้ฟังก์ชันที่เรียกตัวบันทึกก่อนนำทาง ถ้าบันทึกล้มเหลวจะค้างที่หน้าเดิม เมื่อเจ้าของกด Publish ระบบบันทึก Draft และ Branding แล้วตรวจว่าข้อมูลฟอร์มพร้อมก่อนเปิดกล่องยืนยัน หากผู้จัดยกเลิก ระบบคงอยู่ที่หน้า Review โดยเก็บ Draft ที่บันทึกไว้แล้ว หลังเขียน snapshot สำเร็จ ระบบรอให้ปิดกล่องแจ้งผลก่อนเปิดหน้า QR [บันทึกก่อนนำทาง](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/draft.ts#L18-L24) · [Form Setup และทางเข้า Builder](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/setup/EventFormsSetup.tsx#L20-L75) · [บันทึก ตรวจ และยืนยัน Publish](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/setup/EventPublishPanel.tsx#L72-L143)

## Data Structure

| ข้อมูล | สิ่งที่ใช้ต่อในขั้นถัดไป | ที่เก็บ |
| --- | --- | --- |
| `EventDraft` | เวลา การเปิดฟอร์ม ความจุ และชุดคำแปลตามรหัสภาษา | LocalStorage โดยร่างหลายภาษาใช้คีย์ตามผู้ใช้และอีเวนต์ |
| Branding และ Whitelist | สีและสื่อของงาน หรือรายการ `uniqueId` สำหรับต้นแบบนำเข้า | LocalStorage คนละคีย์ แยกผู้ใช้ อีเวนต์ และภาษา |
| Publication receipt | `publishedAt`, `draft`, `branding` และ `forms` ที่ผ่านการตรวจ | LocalStorage โดย snapshot หลายภาษาใช้คีย์ตามผู้ใช้และอีเวนต์ |

เมื่อเปิด workspace ระบบเลือกรายการ Publish ที่บันทึกไว้ก่อน Draft สำหรับบัญชีที่มีสิทธิ์ใช้ข้อมูลตั้งค่าในเครื่อง ส่วน Draft เก่าที่เก็บแยกตามภาษาจะใช้ข้อมูลร่วมจากภาษาเริ่มต้นของอีเวนต์เมื่อหาได้ และรวมข้อความของแต่ละภาษากลับเข้าด้วยกัน [คีย์ Draft และการอ่านฉบับเก่า](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/draft.ts#L58-L74) · [การรวม Draft เก่า](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/draft.ts#L106-L177) · [คีย์ Branding](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/branding.ts#L48-L53) · [คีย์ Whitelist](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/whitelist.ts#L28-L39) · [ลำดับเลือกข้อมูล workspace](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/workspace.ts#L15-L38)

## Algorithm

สมมติงานอบรมเปิดทั้งสองฟอร์มและเลือก Survey แบบ `registered_only` เมื่อผู้จัดปิด Registration แต่เปิด Survey ค้างไว้ `normalizeEventAccess()` ตรวจ `hasSurvey` ก่อน แล้วปรับผลเป็น `public` เพราะเงื่อนไขลงทะเบียนก่อนใช้ไม่ได้แล้ว ถ้าปิด Survey ต่อ ผลจะเป็น `null` การปรับนี้เกิดในหน่วยความจำและเป็นส่วนหนึ่งของการตรวจร่างเมื่ออ่านจากที่เก็บ [เงื่อนไขปรับค่า Survey](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/access.ts#L7-L15) · [สคีมา Draft ใช้ normalizeEventAccess](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/draft.ts#L49-L56)

การเขียน snapshot ตรวจซ้ำว่าข้อมูลผ่านกติกาและยังไม่มี receipt เดิม จากนั้นจึงเขียนข้อมูลครบชุดครั้งเดียว เมื่อมี Web Locks ระบบใช้ lock เดียวคร่อมการตรวจและเขียน กรณีรองรับหลายภาษาใช้ snapshot เดียวสำหรับทุกภาษา [ขั้นตอนเขียนและกันการบันทึกซ้ำ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/publication.ts#L190-L235) · [ทดสอบการคง snapshot หลายภาษา](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/tests/event-setup.cjs#L2491-L2543)

ในการนำเข้า CSV Whitelist ระบบข้ามแถวว่างระหว่างอ่าน CSV แล้วใช้แถวแรกที่อ่านได้เป็นหัวตารางเพื่อระบุคอลัมน์ `Unique ID` แล้วใช้ `Set` จำอีเมลที่ใช้สิทธิ์แล้วและอีเมลที่รับเข้าในรอบนี้ ถ้าไฟล์มี `guest@example.com` และ `GUEST@example.com` การแปลงเป็นตัวพิมพ์เล็กทำให้ทั้งคู่ตรงกับคีย์เดียวกัน แถวที่ซ้ำจึงถูกนับในรายการผิดพลาด การยืนยันนำเข้าจะเตรียมรายการบนหน้าจอ และปุ่ม Save จึงเขียนลง LocalStorage [อ่าน CSV และข้ามแถวว่าง](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/whitelist.ts#L80-L96) · [ตรวจรายการและกรองอีเมลซ้ำ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/whitelist.ts#L122-L186) · [การนำเข้าและบันทึกรายการ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/whitelist/EventWhitelistPanel.tsx#L108-L147)

ดูต่อ [Branding](Branding) · [Registration Builder](Registration-Builder) · [Survey Builder](Survey-Builder) · [QR Code](QR-Code)
