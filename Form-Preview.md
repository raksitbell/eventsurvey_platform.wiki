# Form Preview

ผู้ดูแลลองเปิด Preview หลังเพิ่มคำถาม «ช่วงกิจกรรม» เพื่อดูหน้าตาฟอร์มและทดลองกดส่งขณะยังไม่ได้เลือกคำตอบ Builder ส่งข้อมูลฟอร์มที่กำลังแก้ให้ `FormPreview` โดยตรง เมื่อออกจาก Preview จะกลับไปยัง Builder เดิม ในกรณีที่เปิดด้วยสิทธิ์ดูอย่างเดียว ปุ่มออกจะกลับไปยังหน้าต้นทาง หน้านี้อ้างอิง `main@efdb0e5` [การสลับจาก Builder ไป Preview](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormBuilder.tsx#L1433-L1452)

## กติกาและลำดับงาน

เมื่อเปิดภาษาอังกฤษ Preview เลือกภาษาที่แปลครบ โดยตรวจภาษาไทยก่อนแล้วจึงภาษาอังกฤษ ถ้ายังไม่ครบทั้งคู่จะเริ่มที่ภาษาไทย ในโหมดแก้ไขผู้จัดลองสลับได้แม้ร่างยังแปลไม่ครบ ส่วนโหมดดูอย่างเดียวแสดงปุ่มสลับเมื่อทั้งสองภาษามีสถานะความครบตรงกัน หากไม่ได้เปิดภาษาอังกฤษ Preview แสดงภาษาไทย ระบบตรวจคำถาม Required พร้อมกติกาอีเมลและช่วงตัวเลขที่รองรับ เมื่อกดส่ง ระบบตรวจทุกข้อ เก็บข้อความผิดพลาด แล้วเลื่อนไปยังข้อแรกที่ต้องแก้ เมื่อผ่านจะแสดงหน้าผลสำเร็จแบบจำลองในคอมโพเนนต์ [การเลือกภาษาและเก็บ state](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L37-L57) · [การตรวจรายคำถาม](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L89-L140) · [การกดส่งและหน้าผลสำเร็จ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L200-L261)

```mermaid
flowchart TD
    A["Builder ส่งโครงฟอร์มปัจจุบันให้ Preview"] --> B["ผู้ดูแลกรอกคำตอบทดลอง"]
    B -->|กดส่ง| C["ตรวจแต่ละคำถาม"]
    C --> D{"มีข้อผิดพลาดหรือไม่"}
    D -->|มี| E["แสดงข้อผิดพลาดและเลื่อนไปข้อแรก"]
    E --> B
    D -->|ไม่มี| F["แสดงผลส่งแบบจำลอง"]
    F -->|ลองอีกครั้ง| G["ล้างคำตอบและข้อผิดพลาด คงค่าที่ใช้ตรวจซ้ำ"]
    G --> B
```

Preview ตรวจอีเมลจากการมีอักขระ `@` ส่วนคำถามตัวเลขจะแปลงค่าก่อนเทียบขอบเขตที่ตั้งไว้ การแก้คำตอบอีเมล ตัวเลข หรือ Unique Field ที่เป็นสตริงและมีค่า จะเรียกตัวตรวจทันทีด้วย [เงื่อนไขอีเมลและตัวเลข](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L103-L133) · [การตรวจระหว่างกรอก](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L143-L175)

## โครงสร้างข้อมูล

Preview ใช้ `answers` และ `errors` เป็นออบเจ็กต์ที่ค้นด้วยรหัสคำถาม ตัวอย่าง `answers["field-session"] = "opt-morning"` แสดงการเลือก «รอบเช้า» การเปลี่ยนภาษาจึงเลือกข้อความอีกชุดจากฟอร์มโดยมีกุญแจคำตอบชุดเดิม ถ้าเป็น Checkbox คำตอบจะเป็นรายการรหัสตัวเลือก และการแตะซ้ำจะนำรหัสนั้นออกจากรายการ [สถานะคำตอบและภาษา](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L48-L62) · [การเก็บคำตอบและสลับ Checkbox](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L143-L183)

## อัลกอริทึมตรวจคำตอบและจำลอง Unique Field

1. ไล่คำถามตามลำดับในฟอร์ม แล้วค้นค่าจาก `answers` ด้วยรหัสคำถาม
2. ตรวจว่ามีคำตอบหรือไม่ จากนั้นตรวจเงื่อนไขตามชนิดคำถามและธง Unique Field เก็บข้อผิดพลาดทุกข้อพร้อมจำ ID แรก
3. หากทุกข้อผ่าน เก็บค่า Unique Field ที่ผ่านการปรับรูปแบบไว้ในหน่วยความจำของ Preview แล้วแสดงผลสำเร็จ [การตรวจและบันทึก state เมื่อกดส่ง](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L200-L246)

เช่น ถ้า «ช่วงกิจกรรม» เป็น Required และกดส่งโดยเว้นว่าง Preview จะผูกข้อความเตือนกับ `field-session` เมื่อเลือก `opt-morning` แล้วจึงผ่านข้อนี้ได้ ส่วนคำถามตัวเลขที่ตั้งเป็น Unique Field จะปรับ `007` กับ `7` ให้เป็นค่าเดียวกัน หากทดลองส่ง `007` สำเร็จ แล้วกดตอบอีกครั้งใน Preview เดิม การส่ง `7` จะเจอว่าซ้ำ การตรวจซ้ำใช้ค่าตัวอย่างและค่าจากการลองส่งใน Preview ที่เปิดอยู่ [การปรับค่าก่อนตรวจซ้ำ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L31-L39) · [แหล่งข้อมูลตรวจซ้ำ](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L68-L86) · [การเริ่มทดลองตอบใหม่](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/components/event/form/FormPreview/FormPreview.tsx#L194-L198)

อ่านต่อ [Registration Builder](Registration-Builder) · [Survey Builder](Survey-Builder) · [Participant](Participant) · [Submission Data](Submission-Data)
