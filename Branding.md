# Branding

ผู้จัดเลือกสี โลโก้ และแบนเนอร์แล้วดูผลจาก Preview ได้ทันที ตัวอย่างที่แยกพฤติกรรมสองรุ่นได้ชัดคือแบนเนอร์ขนาด **8 MiB** บน `main@efdb0e5` เบราว์เซอร์ส่งรูปแบบ multipart ผ่าน API ของแอปไปยังดิสก์ ส่วน `dev@08885a8` บน Vercel Preview ที่เชื่อม Private Blob จะส่งไฟล์ตรงจากเบราว์เซอร์เข้า store ร่างและ snapshot ทั้งสองรุ่นอ้างรูปด้วย URL ของ EventSurvey ที่ใช้ UUID เดิม [เส้นทางบน main](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/setup-media-local.ts#L66-L80) · [การเขียนไฟล์ลงดิสก์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/setup-media.ts#L175-L195) · [เส้นทางบน dev](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/core/event/setup-media-local.ts#L63-L94)

## สีและการเตรียมรูป

| สิ่งที่เลือก | ผลกับหน้าผู้เข้าร่วม |
| --- | --- |
| Primary, Secondary, Accent | Primary ใช้กับ Header ส่วน Secondary ใช้เป็นพื้นหลังและเป็นสี Footer จนกว่าจะเลือก `footerColor` ระบบปรับสีข้อความ Accent บนพื้นหลังให้มี contrast อย่างน้อย 4.5 ต่อ 1 เมื่อกำหนดความทึบของ Header หรือ Footer ระบบเลือกสีตัวอักษรจากสีพื้นหลังที่ผสมแล้ว |
| Icon หรือ Wordmark | ตัวเลือก identity รับ PNG/SVG ขนาดไม่เกิน 5 MiB กรอบครอปของ Icon เป็น 1:1 และ Wordmark เป็น 16:5 |
| แบนเนอร์ | รูปต้นทางต้องเล็กกว่า 10 MiB และเปิดอ่านได้ แบนเนอร์ 3:4 ใช้ขนาดขั้นต่ำ 900 × 1200, 1:1 ใช้ 1080 × 1080 และ 16:9 ใช้ 1920 × 1080 ตำแหน่งครอปเป็นอีกค่าหนึ่งที่เก็บคู่กับ URL |
| ไฟล์ที่ใช้บันทึก | แอปลองย่อ JPEG/PNG และเก็บผลเมื่อได้ไฟล์ที่เล็กลง สำหรับ SVG เบราว์เซอร์เตรียมเป็น PNG ก่อนส่งขึ้นเซิร์ฟเวอร์ |

[การเลือกสีและความทึบ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/participant-colors.ts#L30-L79) · [ข้อจำกัดตัวเลือก identity](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/setup/branding/BrandingUploadDialog.tsx#L72-L100) · [กรอบครอป](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/utils/image-upload.ts#L28-L35) · [ขนาดแบนเนอร์](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/banner-layout.ts#L1-L15) · [การย่อรูป](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/utils/image-upload.ts#L231-L252) · [การแปลง SVG](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/core/event/setup-media-local.ts#L96-L114)

## Private Blob บน dev

```mermaid
sequenceDiagram
    participant UI as เบราว์เซอร์ผู้จัด
    participant API as EventSurvey API
    participant Blob as Private Blob
    UI->>API: prepare พร้อมชนิดและขนาด
    API-->>UI: UUID และ URL อัปโหลดชั่วคราว
    UI->>Blob: PUT ข้อมูลภาพ
    UI->>API: complete ด้วย UUID เดิม
    API->>Blob: ตรวจไบต์และเขียนหรือยืนยัน manifest
    API->>Blob: ยกเลิกวันหมดอายุของรูป
    API-->>UI: URL ถาวรของ EventSurvey
    UI->>API: บันทึก URL ลงร่างของอีเวนต์
```

ในเส้นทางที่สำเร็จ `prepare` ตรวจสิทธิ์ `manage_event` อีเวนต์และสถานะ draft ก่อนออก URL สำหรับเขียนรูปที่ path เดียวตามชนิดไฟล์ เมื่ออัปโหลดแล้วตัวรูปมีอายุหนึ่งวัน ขั้น `complete` ตรวจจำนวนไบต์และชนิดภาพจริง จากนั้นเขียนหรือยืนยัน **manifest** ซึ่งระบุอีเวนต์ ประเภทรูป MIME type และขนาด แล้วจึงยกเลิกวันหมดอายุและคืน `/api/event/setup/media/<uuid>` [สิทธิ์และสถานะอีเวนต์](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/app/api/event/setup/media/route.ts#L65-L90) · [เงื่อนไข URL อัปโหลด](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/services/event/setup-media-blob.ts#L44-L64) · [ขั้น complete](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/services/event/setup-media-blob.ts#L86-L122)

| จุดที่เกิดปัญหา | สิ่งที่เกิดขึ้น |
| --- | --- |
| Vercel ยังไม่ได้เชื่อม store หรือเปิดใช้ดิสก์โดยไม่มีพาธที่ใช้ได้ตามการตั้งค่า | เมื่อไม่มี backend ที่กำหนดไว้ `prepare` ตอบ `503 SETUP_MEDIA_STORAGE_UNAVAILABLE` ก่อนส่งไฟล์ โหมดดิสก์ที่ตั้งค่าถูกต้องใช้ multipart ผ่าน API |
| การเขียน manifest ล้มเหลว | รูปยังหมดอายุในหนึ่งวัน เมื่อยืนยัน manifest ไม่ได้ แอปยังไม่คืน URL ที่ใช้บันทึกได้ |
| เขียน manifest ได้ แต่ยกเลิก TTL ล้มเหลว | ระหว่างที่รูปยังมีวันหมดอายุ แอปปฏิเสธการอ่านและการอ้างรูปในร่าง ผู้เรียกสามารถส่ง `complete` ซ้ำด้วย UUID เดิมขณะที่ไฟล์ยังอยู่ |
| อัปโหลดไม่สำเร็จ แต่ผู้จัดยังต้องการเก็บร่าง | ไฟล์ไม่เกิน 1 MiB เก็บสำรองในเบราว์เซอร์เดิมได้ ร่างฝั่งเซิร์ฟเวอร์เก็บค่าเดิมพร้อมทำเครื่องหมาย `pendingMedia` รายภาษาจนกว่าจะแก้ไข ผู้จัดต้องจัดการรูปที่ค้างก่อน Publish |

[เลือก Blob หรือ disk](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/services/event/setup-media-blob.ts#L22-L26) · [การตอบ prepare](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/app/api/event/setup/media/route.ts#L39-L55) · [ตรวจการตั้งค่าดิสก์](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/services/event/setup-media.ts#L133-L144) · [รูปที่พร้อมใช้](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/services/event/setup-media-blob.ts#L110-L137) · [เทสต์การลองใหม่](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/tests/event-setup-blob.cjs#L128-L166) · [การเก็บรูปสำรอง](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/core/event/setup-media-local.ts#L143-L168)

## ผู้เข้าร่วมเปิดรูปได้เมื่อใด

เมื่อผู้ชมเรียก URL รูป แอปตรวจว่ามีรูปที่พร้อมใช้และ snapshot ของงานสถานะ `scheduled`, `open` หรือ `closed` อ้างรูปนั้นอยู่หรือไม่ ถ้ายังเป็นรูปของ draft ผู้เรียกต้องมี session และสิทธิ์จัดการอีเวนต์ ผู้ชมทั่วไปจะได้ `404` เมื่อผ่านการตรวจในโหมด Blob แอปส่ง `307` ไปยัง URL อ่านชั่วคราว อายุ 60 วินาที [การตรวจ snapshot และสิทธิ์](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/app/api/event/setup/media/%5Bid%5D/route.ts#L25-L57) · [การออก URL อ่าน](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/services/event/setup-media-blob.ts#L140-L147)

การทดสอบจริงใน Chrome บน Preview ของ #83 ใช้แบนเนอร์ BMP 8,388,608 ไบต์ ได้ `404` ก่อน Publish และอ่านรูปหลัง Publish ได้ `200` โดย SHA-256 ตรงกับไฟล์ต้นฉบับ หลังรวม #84 ชุด CI ของ `dev@08885a8` ผ่าน 261/261 รวมเทสต์ที่จำลอง Blob SDK ล้มเหลว ก่อนใช้งาน Production ให้เชื่อม private store แยกและตรวจว่าต้องย้ายรูปเดิมบน volume โดยรักษา UUID หรือไม่ [Preview #83](https://github.com/raksitbell/eventsurvey_platform/pull/83) · [ผล CI บน dev](https://github.com/raksitbell/eventsurvey_platform/actions/runs/44690458139) · [วิธีย้ายรูป](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/README.md#L101-L109)

ดูต่อ [Event Setup](Event-Setup) · [Participant](Participant) · [LCD](LCD)
