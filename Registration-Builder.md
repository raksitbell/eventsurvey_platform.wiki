# Registration Builder

สมมติผู้ดูแลอยากให้ผู้เข้าร่วมเลือกช่วงกิจกรรมตอนลงทะเบียน เปิด `/form/registration` เพื่อสร้างคำถาม «ช่วงกิจกรรม» พร้อมตัวเลือก «รอบเช้า» และ «รอบบ่าย» เมื่อบันทึก Builder รับฟอร์มฉบับร่างพร้อมรหัสจากเซิร์ฟเวอร์กลับมาใช้แก้ไขต่อ หน้านี้ยึดโค้ดบน `dev` ที่ `b0e0296` เป็นหลัก [จุดเปิด Registration Builder](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28event%29/form/registration/page.tsx#L1-L7) · [การบันทึกใน Builder](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/form/FormBuilder.tsx#L558-L601)

## กติกาและลำดับงาน

ฟอร์มหนึ่งประเภทมีอยู่ได้หนึ่งรายการที่ยังใช้งานในอีเวนต์เดียวกัน หากคำขอสร้างพบ Draft ของประเภทเดียวกัน บริการจะส่งคำขอไปแก้ Draft นั้น ถ้าพบฟอร์มสถานะอื่นที่ยังอยู่ ระบบคืนข้อขัดแย้ง ฟอร์มใหม่เริ่มที่ `draft` และเนื้อหาที่พ้น Draft จะถูกล็อกตามกติกาสถานะ [กติกาสร้างฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1401-L1435) · [สิ่งที่ทำได้ตามสถานะ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/forms/lifecycle.ts#L38-L51)

ปุ่มบันทึกเลือก `POST /api/event/forms` เมื่อยังไม่มี Form ID และ `PUT /api/event/forms/[id]` เมื่อแก้ของเดิม BFF ตรวจ session สิทธิ์ตามประเภทฟอร์มและอีเวนต์ และโครงข้อมูลก่อนเรียกบริการ บริการแยกบันทึกหัวข้อฟอร์ม คำถาม ตัวเลือก และคำแปลลง Mock API [Builder เลือก POST หรือ PUT](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/form/FormBuilder.tsx#L558-L586) · [POST Handler](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/event/forms/route.ts#L58-L84) · [PUT Handler](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/event/forms/%5Bid%5D/route.ts#L79-L116) · [การเขียนรายการที่เกี่ยวข้อง](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1437-L1461)

ถ้า PUT ตอบ `404`, `FORM_NOT_FOUND` หรือแจ้งว่ารหัสคำถามหรือตัวเลือกไม่ได้อยู่ในรายการแม่ Builder จะลอง POST ใหม่โดยส่ง payload ที่ตัดรหัสเดิมออก คำขอ POST ยังต้องผ่านกติกาฟอร์มประเภทเดียวกันของอีเวนต์ [ทางเดินเมื่อ PUT ไม่สำเร็จ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/form/FormBuilder.tsx#L564-L595)

```mermaid
flowchart TD
    A["ผู้ดูแลแก้ฟอร์มใน Builder"] --> B["Save ส่ง POST หรือ PUT"]
    B --> C["BFF ตรวจข้อมูลและสิทธิ์ก่อนเรียกบริการบันทึก"]
    C --> D{"บันทึกสำเร็จหรือไม่"}
    D -->|สำเร็จ| F["Builder รับ FormRecord และรหัสจากเซิร์ฟเวอร์"]
    D -->|มีข้อผิดพลาด| E{"เป็น PUT ที่เข้าเงื่อนไขลองใหม่หรือไม่"}
    E -->|ใช่| H["ส่ง POST โดยตัดรหัสเดิมจาก payload"]
    H --> C
    E -->|ไม่ใช่| I["แสดงข้อผิดพลาด"]
```

## โครงสร้างข้อมูล

Builder ส่ง `Form` ที่มี `head.th` และ `head.en` พร้อมรายการ `questions` แต่ละคำถามมีชนิด `display_order` ธง `is_required` และ `is_unique` และข้อความตามภาษา ตัวเลือกหนึ่งตัวมีคำแปลได้สองภาษาโดยใช้รหัสเดียวกัน `FormRecord` ที่ตอบกลับเพิ่ม Form ID, Event ID, สถานะ และธงสำหรับ UI [ชนิดข้อมูลของ Builder](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/types/event/form.ts#L40-L114) · [รหัสตัวเลือกที่ใช้ร่วมกัน](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/form/FormBuilder.tsx#L102-L114)

| รหัสสมมติ | ข้อความไทย | ข้อความอังกฤษ |
| --- | --- | --- |
| `field-session` | ช่วงกิจกรรม | Session |
| `opt-morning` | รอบเช้า | Morning |
| `opt-afternoon` | รอบบ่าย | Afternoon |

รหัสในตารางเป็นชื่อสมมติสำหรับอ่านตัวอย่าง API รับ UUID สำหรับรหัสที่ส่งมา และเซิร์ฟเวอร์กำหนดรหัสให้คำถามหรือตัวเลือกใหม่ **Required** ระบุว่าต้องมีคำตอบ ส่วน **Unique Field** ระบุว่าค่านั้นใช้ตรวจซ้ำได้ ตัวอย่างนี้ตั้งช่วงกิจกรรมเป็น Required และให้หลายคนเลือกช่วงเดียวกันได้ เนื่องจากคำถามแบบเลือกตัวเลือกอยู่นอกชนิดที่ Builder ให้ตั้งเป็น Unique Field [รูปแบบ ID ของ API](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/validation/forms.ts#L18-L60) · [ชนิดคำถามที่รองรับ Unique Field](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/types/event/form.ts#L21-L25) · [เงื่อนไข ID ของคำถามใหม่](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L765-L781)

## อัลกอริทึมตรวจลำดับและกู้คืนเมื่อบันทึกไม่ครบ

ตอนสร้าง payload Builder ใช้ตำแหน่งในรายการคำนวณ `display_order` ใหม่ เริ่มจาก 1 ที่ BFF ตัวตรวจเก็บลำดับที่พบแล้วใน `Set` หากพบลำดับเดิม เช่น คำถามสองข้อส่งลำดับ `1, 1` จะระบุตำแหน่งข้อหลังในผล validation ตัวตรวจยังเปิด `Set` ใหม่สำหรับลำดับตัวเลือกชุดอังกฤษของแต่ละคำถาม [การจัดลำดับจาก Builder](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/form/FormBuilder.tsx#L468-L508) · [ตัวตรวจลำดับซ้ำ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/validation/forms.ts#L161-L208)

ในการแก้ Draft บริการจับ snapshot ของฟอร์มและรายการที่เกี่ยวข้องก่อนเขียน หากเขียนได้บางส่วนแล้วเกิดข้อผิดพลาด บริการพยายามลบรายการที่เพิ่มเกินจาก snapshot และคืนค่ารายการเดิม นี่คือการชดเชยการเขียนทีละคำขอของ Mock API ผลการกู้คืนจึงขึ้นอยู่กับว่าคำขอชดเชยสำเร็จด้วยหรือไม่ [การเก็บ snapshot และทางเดินเมื่อผิดพลาด](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1464-L1513) · [การคืนรายการ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1229-L1268) · [การรายงานเมื่อชดเชยไม่สำเร็จ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1291-L1307)

สำหรับการสร้างฟอร์มใหม่ บริการอาจเปิดแฟล็กประเภทฟอร์มบน Event ก่อนเขียนตัวฟอร์ม ถ้าการเขียนล้มเหลว ขั้นกู้คืนพยายามลบฟอร์มใหม่และรายการลูกที่เขียนไปแล้ว แฟล็กบน Event จึงอาจยังเป็น `true` [การอัปเดต Event และการเขียนฟอร์มใหม่](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1437-L1461) · [รายการที่ลบเมื่อสร้างฟอร์มไม่ครบ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/forms.ts#L1271-L1289)

อ่านต่อ [Survey Builder](Survey-Builder) · [Form Preview](Form-Preview) · [Schema Guide](Schema-DBML)
