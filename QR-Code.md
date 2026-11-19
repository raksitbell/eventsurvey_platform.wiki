# QR Code

เจ้าของอีเวนต์เปิด `/event/qr` เพื่อดู URL ที่นำไปแชร์และดาวน์โหลดภาพ QR สำหรับฟอร์ม เมื่อผู้เข้าร่วมสแกนภาพ โทรศัพท์จะเปิด URL ของงาน เช่น `https://events.example/event/data-workshop/register` ตัวอย่างนี้ใช้โดเมนสมมติ หน้านี้อ้างอิงสาขา `feature/event-setup` ที่ commit `e38704a` [หน้าแชร์และปุ่มดาวน์โหลด](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/qr/PublishedQrPanel.tsx#L109-L179) · [เส้นทางของ URL แต่ละชนิด](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/public-event-paths.ts#L35-L52)

## Logic

บริการแชร์ใช้ผู้ใช้จาก session ตรวจว่าบัญชียังใช้งานอยู่ เป็น `event_owner` และมีอีเวนต์ที่ได้รับมอบหมาย จากนั้นตรวจว่าอีเวนต์ฝั่งเซิร์ฟเวอร์อยู่ในสถานะ `open` หรือ `closed` และ slug ตรงกับอีเวนต์สาธารณะรายการเดียว Receipt จาก [Event Setup](Event-Setup) อยู่ใน LocalStorage ส่วนบริการแชร์อ่านอีเวนต์ที่ได้รับมอบหมายจาก Mock API [กติกาสถานะและการค้นหา slug](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L41-L57) · [การตรวจเจ้าของและโหลดอีเวนต์ที่ได้รับมอบหมาย](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L212-L257)

ระบบคืนลิงก์ฟอร์มเมื่อเปิดฟอร์มชนิดนั้นและพบนิยามฟอร์มที่เข้าเกณฑ์ เช่น มีชื่อและมีคำถามอย่างน้อยหนึ่งข้อ Registration แบบ Private และ Survey ที่ต้องลงทะเบียนก่อนยังรอระบบตรวจสิทธิ์ผู้เข้าร่วม จึงไม่มีลิงก์ฟอร์มในผลลัพธ์ชุดนี้ การมีลิงก์ฟอร์มหมายถึงแชร์ปลายทางได้ ส่วนสถานะรับคำตอบตรวจอีกครั้งเมื่อเปิดหน้า Participant [ตรวจเงื่อนไขก่อนให้ลิงก์ฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L60-L103) · [สถานะฟอร์มเมื่อเปิดปลายทาง](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L275-L312)

## Flow

```mermaid
sequenceDiagram
    participant U as เจ้าของอีเวนต์
    participant P as หน้า QR
    participant B as Next.js BFF
    participant M as Mock API
    U->>P: เปิดหน้าแชร์
    P->>B: ขอ share-links
    B->>M: ตรวจบัญชี อีเวนต์ และฟอร์ม
    B-->>P: URL และช่วงเวลาที่แชร์ได้
    U->>P: ดาวน์โหลด QR ของฟอร์ม
    P->>B: ขอภาพตามชนิดฟอร์ม
    B->>M: ตรวจความพร้อมของ URL อีกครั้ง
    B-->>P: PNG หรือสถานะข้อผิดพลาด
```

ปลายทาง `GET /api/event/share-links/qr` รับ `kind` เป็น `registration` หรือ `survey` ถ้าชนิดฟอร์มผิด ตอบ 400 ถ้าไม่มี URL ที่แชร์ได้ ตอบ 404 และถ้าบัญชีขาดสิทธิ์ ตอบ 403 เมื่อขอด้วย `download=1` ระบบเพิ่ม header สำหรับดาวน์โหลดไฟล์ [API รายการลิงก์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/api/event/share-links/route.ts#L8-L24) · [API ภาพ QR และผลลัพธ์ข้อผิดพลาด](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/api/event/share-links/qr/route.ts#L10-L44)

## Data Structure

ผลจาก `share-links` มี `links.event` เป็น URL ของงานและ `links.registration` กับ `links.survey` เป็น URL หรือ `null` ฟิลด์ `windows` เก็บเวลาเปิด–ปิดของฟอร์มแต่ละชนิดเมื่อมีลิงก์ และ `eventEndsAt` เก็บเวลาจบงาน หน้า Public Event มี `formLinks` ของตัวเอง โดยหนึ่งรายการมี `href` และอาจมี `qrDataUrl` เพื่อแสดงภาพในหน้าเว็บ [ชนิดข้อมูลลิงก์และช่วงเวลา](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/types/event/public-event.ts#L7-L29) · [ประกอบข้อมูล public form links](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L175-L187)

## Algorithm

1. อ่าน origin จาก `APP_URL` หรือ `NEXT_PUBLIC_APP_URL` ตรวจรูปแบบและใช้ HTTPS เป็นหลัก โดยอนุญาต HTTP แบบ loopback ใน development
2. สร้าง path จาก slug ที่ผ่านการตรวจ เช่น `data-workshop` ได้ `/event/data-workshop/register` สำหรับ Registration แล้วประกอบกับ origin ด้วย `new URL()`
3. ส่ง URL ที่ได้ให้ไลบรารี `qrcode` ซึ่งตั้งค่าแก้ข้อผิดพลาดระดับ `M` มีขอบภาพ 4 หน่วย และใช้สเกล 12 สำหรับ PNG กับสเกล 6 สำหรับ Data URL

ตัวอย่าง URL ในย่อหน้าแรกจึงเป็นข้อความที่เข้ารหัสลงในภาพ เมื่อเปิดจาก QR จะเข้าสู่หน้า Registration และใช้กติกาเวลาและความจุของปลายทาง [ตรวจ origin และประกอบ URL](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/share-links.ts#L6-L43) · [ตั้งค่าไลบรารี qrcode](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/core/event/share-qr.ts#L1-L14) · [ทดสอบสิทธิ์ผู้สร้างลิงก์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/tests/event-share-links.cjs#L134-L164)

ดูต่อ [Participant](Participant) · [Event Setup](Event-Setup) · [LCD](LCD)
