# Event Setup

เมื่อเจ้าของอีเวนต์แก้ชื่องานแล้วกด Publish มีข้อมูลสองฉบับให้ตามรอย คือ **draft** ที่แก้ต่อได้ และ **publication snapshot** ที่เซิร์ฟเวอร์ใช้ให้บริการผู้เข้าร่วม ทั้ง `main@efdb0e5` และ `dev@08885a8` บันทึกสองฉบับนี้กับอีเวนต์ใน Mock API โดยเข้ารหัสข้อมูล Setup ก่อนเขียน ส่วนร่างเก่าจากเบราว์เซอร์มีไว้ให้ผู้ใช้ยืนยันการกู้คืน [การเก็บ Setup](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/setup.ts#L70-L79) · [การเข้ารหัส](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/setup-storage.ts#L18-L32) · [เทสต์กู้ร่างและใบยืนยันการเผยแพร่เดิม](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/tests/event-setup-api.cjs#L175-L192)

## จาก Details ถึง Publish

ใน `/event/details` ผู้จัดแก้ข้อมูลและสื่อของงานได้ในหน้าเดียว ปุ่มไปต่อจะตรวจชื่อและสถานที่ของทุกภาษาที่เปิดใช้ รวมถึงลำดับวันเริ่มและสิ้นสุด เมื่อข้อมูลครบจึงบันทึก draft และ Branding ก่อนเปิดหน้า Publish ผู้จัดยังเปิด Whitelist และ Builder ตามสิทธิ์ได้จาก Details ส่วนหน้า Form Setup เปิด Builder ของ Registration และ Survey ได้เช่นกัน [การบันทึก Details](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/setup/EventDetailsForm.tsx#L51-L62) · [การตรวจและนำทาง](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/setup/EventDetailsForm.tsx#L88-L97) · [ทางเข้า Whitelist และ Builder](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/setup/EventDetailsForm.tsx#L129-L146) · [Form Setup](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/setup/EventFormsSetup.tsx#L34-L85)

```mermaid
flowchart TD
    Start["เจ้าของกด Publish"] --> Save{"บันทึกร่างและ Branding สำเร็จ?"}
    Save -->|สำเร็จ| Confirm{"ยืนยันการเผยแพร่?"}
    Save -->|ล้มเหลว| Fix["คงอยู่ที่หน้าเดิมและแสดงสาเหตุ"]
    Confirm -->|ยกเลิก| Review["กลับไปตรวจ Preview"]
    Confirm -->|ยืนยัน| API["ส่ง eventId, revision และภาษาให้เซิร์ฟเวอร์"]
    API --> Gate{"สิทธิ์ สถานะ revision และข้อมูลพร้อม?"}
    Gate -->|ไม่ผ่าน| Fix
    Gate -->|ผ่าน| Write["เขียน snapshot และสถานะอีเวนต์"]
    Write -->|เขียนสำเร็จ| Success["แสดงผลสำเร็จและเปิดหน้า QR ได้"]
    Write -->|เขียนล้มเหลว| Fix
```

ปุ่ม Publish บันทึกงานก่อนเปิดกล่องยืนยัน เมื่อยืนยันจึงส่ง `POST /api/event/setup/publish` ตาม revision ที่เพิ่งอ่าน ผู้ใช้ที่ยกเลิกยังกลับมาแก้ร่างที่บันทึกแล้วได้ เมื่อเซิร์ฟเวอร์ตอบสำเร็จ ปุ่มในกล่องแจ้งผลพาไป `/event/qr` [ลำดับในหน้าจอ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/setup/EventPublishPanel.tsx#L111-L145) · [การตรวจ session และ eventId](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/app/api/event/setup/publish/route.ts#L9-L21)

## เงื่อนไขที่เปลี่ยนผลลัพธ์

| สถานการณ์ | ผลที่เกิดขึ้น |
| --- | --- |
| Save Draft แล้วข้อมูลเหมือนฉบับปัจจุบัน | ได้สถานะเดิมกลับมา ถ้าข้อมูลเปลี่ยน เซิร์ฟเวอร์จึงตรวจ revision และเพิ่ม revision เมื่อบันทึกสำเร็จ การเขียนทับร่างที่เปลี่ยนไปแล้วได้ `409 SETUP_CONFLICT` |
| Public ปิด Registration หรือ Survey | เลือกเปิดได้ศูนย์ หนึ่ง หรือสองฟอร์ม เมื่อปิด Survey ค่า `surveyAccess` เป็น `null` เมื่อเปิด Survey อย่างเดียวจะเป็น Direct และเมื่อเปิดทั้งคู่จึงเลือก Registration Required ได้ |
| Private | บังคับเปิด Registration ก่อน Publish ต้องมี Whitelist ที่บันทึกแล้วอย่างน้อยหนึ่งรายการ ผูกกับ Registration และ Unique Field ปัจจุบัน |
| มีรูปที่ยังรออัปโหลด | API ตอบ `422 SETUP_MEDIA_PENDING` ผู้จัดกลับไปอัปโหลดรูปอีกครั้งหรือนำรูปที่ค้างออก แล้วบันทึกร่างก่อนลองใหม่ |
| Publish ฟอร์มที่เปิดใช้ | เซิร์ฟเวอร์เลือกฟอร์มชนิดนั้น ตรวจว่าอยู่ในอีเวนต์เดียวกัน และใช้ตัวตรวจของ Builder เมื่อฟอร์มอยู่ในสถานะ draft จากนั้นบันทึกนิยามและช่วงเวลาไว้ใน snapshot |
| เซิร์ฟเวอร์บันทึกสำเร็จ แต่ผู้จัดส่งคำขอเดิมซ้ำ | เมื่อมี snapshot อยู่แล้วและ revision ปัจจุบันเท่ากับ revision ที่ส่งมาบวกหนึ่ง เซิร์ฟเวอร์คืนข้อมูลที่เผยแพร่แล้ว |

[การเทียบ revision ตอนบันทึก](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/setup.ts#L131-L155) · [กติกาสิทธิ์ฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/access.ts#L8-L17) · [การผูก Whitelist](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/whitelist.ts#L96-L115) · [เงื่อนไข Publish และฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/setup.ts#L357-L398) · [ตัวตรวจฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/core/event/publication.ts#L165-L174)

## ตัวอย่าง revision และสถานะงาน

สมมติร่างที่พร้อมเผยแพร่มี revision `2` และงานจะเริ่มพรุ่งนี้ เจ้าของยืนยัน Publish ด้วย revision `2` เมื่อผ่านการตรวจ เซิร์ฟเวอร์เขียน revision `3` พร้อมรายละเอียดงาน Branding และฟอร์มที่เปิดใช้ แล้วตั้งสถานะเป็น `scheduled` หากงานเริ่มแล้วแต่ยังไม่จบ สถานะเป็น `open` ส่วนงานที่ถึงเวลาสิ้นสุดแล้วเป็น `closed` การ Save Draft อย่างเดียวไม่มีขั้นเปลี่ยนสถานะนี้ [สร้าง snapshot และกำหนดสถานะ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/setup.ts#L401-L433)

บน `dev` หน้า Setup รอข้อมูล workspace ล่าสุดก่อนให้แก้ไข และ service อ่านอีเวนต์ล่าสุดก่อนบันทึก ช่วยให้การบันทึก Branding แล้วไปหน้า Publish ทันทีใช้ revision ปัจจุบัน กรณี 8 MiB ที่ทดสอบบน Preview ผ่านจาก revision `2` ถึง `3` ด้วยการยืนยันครั้งเดียว [การอ่าน workspace](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/hooks/useEventWorkspace.ts#L28-L66) · [การอ่านอีเวนต์](https://github.com/raksitbell/eventsurvey_platform/blob/08885a89c89675fac7e5a2bc08b7d9d5a1428ed6/src/services/event/setup.ts#L29-L38) · [ผลทดสอบ Preview #83](https://github.com/raksitbell/eventsurvey_platform/pull/83)

ดูต่อ [Branding](Branding) · [Form Preview](Form-Preview) · [QR Code](QR-Code) · [Participant](Participant)
