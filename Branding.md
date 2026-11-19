# Branding

สมมติผู้จัดต้องการให้หน้างานใช้หัวสีเข้ม พื้นหลังสีอ่อน และลิงก์ในโทนเดียวกับโลโก้ หน้า `/event/branding` ให้ปรับสีและสื่อแล้วดูผลใน Participant Preview หน้านี้อ้างอิงสาขา `feature/event-setup` ที่ commit `e38704a` โดย Preview ใช้ Branding จากเบราว์เซอร์ของผู้จัด ส่วนหน้า Public Event ใน commit นี้ใช้ค่า Branding เริ่มต้นและอาจอ่าน banner จากข้อมูลฝั่งเซิร์ฟเวอร์ [Preview โหลด Branding](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/participant/ParticipantEventPreviewPanel.tsx#L33-L54) · [Branding บน Public Event](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L189-L209)

## Logic

| ค่า | การใช้บน Participant Screen |
| --- | --- |
| Primary | สีแถบส่วนหัวและสีตัวแทนของสื่อ |
| Secondary | พื้นที่เนื้อหาและพื้นผิวของหน้าผู้เข้าร่วม |
| Accent | สีเน้นและสีตั้งต้นสำหรับคำนวณลิงก์ที่อ่านได้ |

ตัวเลือกสีรับค่า HEX หกหลัก เช่น `#FF0000` ช่อง HEX และชุดสีสำเร็จรูปเรียกตัวบันทึกชุดเดียวกัน เมื่อบันทึกล้มเหลว สีเดิมยังคงอยู่และตัวเลือกแสดงข้อผิดพลาด หลังมี receipt การเผยแพร่แล้ว ตัวแก้ไขปฏิเสธการเปลี่ยน Branding ในเบราว์เซอร์ [บทบาทสีใน Participant Screen](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/participant-colors.ts#L47-L60) · [การเลือกสีและจัดการบันทึกล้มเหลว](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/setup/branding/BrandingColorPicker.tsx#L35-L47) · [ตรวจค่า HEX](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/setup/branding/BrandingColorPicker.tsx#L122-L151) · [เงื่อนไขใน useEventBranding](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/hooks/useEventBranding.ts#L21-L51)

## Flow

```mermaid
flowchart TD
    Start["ผู้จัดแก้ Branding"] --> Color["แปลงสีที่เลือกเป็น HEX"]
    Start --> Media["เปิดไฟล์และตรวจรูป"]
    Media --> Ready["เตรียม Data URL"]
    Color --> Store{"ตรวจสคีมาและบันทึกได้?"}
    Ready --> Store
    Store -->|ได้| Preview["อัปเดตค่าและ Preview"]
    Store -->|ไม่ได้| Error["แสดงข้อผิดพลาดและคงค่าเดิม"]
```

รูปต้องอยู่ในประเภทที่รองรับและมีขนาดน้อยกว่า 10 MiB เบราว์เซอร์ต้องเปิดรูปได้ และ banner ต้องผ่านขนาดขั้นต่ำของรูปแบบที่เลือก สำหรับ JPEG และ PNG ที่ใหญ่เกินเกณฑ์ปรับภาพ ระบบลองลดขนาดโดยรักษาสัดส่วนและเก็บไฟล์ที่เล็กกว่า ก่อนแปลงเป็น Data URL ระบบตรวจว่าข้อมูลภาพที่จะบันทึกมีขนาดไม่เกิน 1 MiB [ชนิดและขนาดไฟล์ที่รับ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/utils/image-upload.ts#L1-L42) · [การย่อภาพ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/utils/image-upload.ts#L197-L239) · [ตรวจรูปและสร้าง Data URL](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/utils/image-upload.ts#L244-L277)

## Data Structure

`EventBranding` เก็บสีหลักสามค่าเป็นสตริง ส่วน `logo` และ `banner` เป็น `null` หรือออบเจ็กต์ที่มี `name` กับ `url` สำหรับภาพที่เตรียมจากไฟล์ `url` เป็น Data URL ที่เก็บข้อมูลภาพไว้ในข้อความได้ Banner เพิ่ม `cropPosition` ได้ในช่วง 0–100 ทำให้เปลี่ยนจุดจัดวางโดยใช้ข้อมูลภาพเดิม ข้อมูลเก็บเป็น JSON ใน LocalStorage โดยแยกคีย์ตามผู้ใช้ อีเวนต์ และภาษา [ชนิด EventBranding](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/types/event/branding.ts#L1-L27) · [สคีมาและคีย์ของ Branding](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/branding.ts#L13-L74)

## Algorithm

สี `#FF0000` แยกเป็น RGB `(1, 0, 0)` หลังหารช่องสีทุกช่องด้วย 255 ค่าสูงสุดคือ 1 และต่ำสุดคือ 0 จึงได้ความสว่าง 1 และความอิ่มสี `(1 - 0) / 1 = 1` ช่องสีแดงมีค่าสูงสุดและช่องเขียวกับน้ำเงินเท่ากัน จึงได้มุม Hue 0° หรือสีแดง เมื่อเลื่อนตัวเลือกสี ระบบแปลง HSV กลับเป็น HEX สำหรับการบันทึก [การแปลง HEX และ HSV](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/branding-colors.ts#L18-L66)

สีลิงก์มีอีกขั้นหนึ่ง เมื่อ Accent บน Secondary มี contrast ต่ำกว่า 4.5 ต่อ 1 ระบบค่อย ๆ ขยับสีลิงก์เข้าหาสีข้อความดำหรือขาวที่เลือกสำหรับพื้นนั้น แล้ววัดซ้ำจากสี HEX ที่ปัดเศษแล้ว CSS ยังได้รับ Accent ต้นฉบับผ่านตัวแปรแยกต่างหาก [การปรับสีลิงก์ตามพื้นหลัง](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/participant-colors.ts#L26-L59)

ดูต่อ [Event Setup](Event-Setup) · [Participant](Participant) · [LCD](LCD)
