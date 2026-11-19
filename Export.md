# Export

ผู้จัดงานเปิด `/event/exports` เพื่อดาวน์โหลดคำตอบของฟอร์มลงทะเบียนหรือพิมพ์ยอดสรุป หน้านี้อ้างอิง `dev` ที่ `b0e0296` และเริ่มจากข้อมูล `ReportingData` ที่ BFF จำกัดตามสิทธิ์และปิดบังค่าที่เข้าข่ายข้อมูลส่วนบุคคลไว้แล้ว [การโหลดข้อมูลหน้า Export](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ExportsView.tsx#L25-L38) · [กติกากรองข้อมูลที่ส่งให้หน้าเว็บ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L179-L225) · [การปิดบังค่าส่วนบุคคล](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L143-L169)

## กติกาและลำดับงาน

หน้า Export ใช้เฉพาะคำตอบที่ผูกกับฟอร์มซึ่งรายงานให้ค่า `approved` เป็นจริง ใน `dev` ค่านี้มาจากสถานะ `scheduled`, `open` หรือ `closed` ของฟอร์ม เมื่อไม่มีคำตอบที่เข้าเกณฑ์ ปุ่มทั้งสามแบบจะปิดใช้งาน ส่วนปุ่ม CSV บนหน้า [Submission Data](Submission-Data) ใช้แถวที่ผ่านตัวกรองฟอร์มและการค้นหาของหน้านั้น [กติกา approved ใน Reporting](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L418-L426) · [ปุ่มและเงื่อนไขใน Export](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ExportsView.tsx#L85-L113) · [การส่งออกจากหน้ารายการส่ง](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ResponsesView.tsx#L54-L73) · [ปุ่มส่งออกหน้ารายการส่ง](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ResponsesView.tsx#L102-L114)

```mermaid
flowchart TD
    A["ReportingData ที่จำกัดตามสิทธิ์"] --> B["เลือกคำตอบของฟอร์มที่ approved"]
    B --> C{"มีคำตอบที่ส่งออกได้หรือไม่"}
    C -->|ไม่มี| D["ปิดปุ่มส่งออก"]
    C -->|มี| E["CSV รายคำตอบ"]
    C -->|มี| F["CSV สรุปรายฟอร์ม"]
    C -->|มี| G["พิมพ์สรุปหรือบันทึก PDF"]
```

## โครงสร้างข้อมูล

CSV รายคำตอบมีคอลัมน์คงที่สำหรับ ID ผู้ตอบ และเวลาส่ง จากนั้นต่อด้วยชุดคอลัมน์จาก `answers[].fieldId` หัวคอลัมน์ใช้ข้อความ `label` ส่วนการจับคู่คำตอบใช้รหัสคงที่ CSV สรุปมีหนึ่งแถวต่อฟอร์มที่เข้าเกณฑ์พร้อมยอดคำตอบ ตารางสำหรับพิมพ์ก็แสดงยอดตามฟอร์ม [โครงสร้างแถว CSV](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/export.ts#L2-L18) · [การสร้าง CSV สรุป](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ExportsView.tsx#L50-L69) · [ตารางสำหรับพิมพ์](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ExportsView.tsx#L137-L158)

## อัลกอริทึมแปลงคำตอบเป็น CSV

ตัวแปลงสร้าง `Map` จากคู่ `fieldId` และชื่อคอลัมน์ที่พบในแถวทั้งหมด จากนั้นเดินทีละแถวตามลำดับคอลัมน์เดียวกัน เซลล์ที่แถวนั้นไม่มีคำตอบคืนสตริงว่าง ตัวอย่างสองแถวในตารางนี้ใช้คำถาม «ช่วงกิจกรรม» เดียวกับหน้า Builder และคำถามหมายเหตุเพิ่มเติม [โค้ดสร้างคอลัมน์และเติมช่องว่าง](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/export.ts#L2-L18)

| ID | ช่วงกิจกรรม · `field-session` | หมายเหตุ · `field-note` |
| --- | --- | --- |
| response-a | รอบเช้า | กลุ่ม "A", ชั้น 1 |
| response-b | รอบบ่าย | |

ตอนแปลงเป็น CSV ระบบครอบค่าทุกช่องด้วยเครื่องหมายคำพูด และซ้อนเครื่องหมายคำพูดในเนื้อหาจากหนึ่งตัวเป็นสองตัว ค่าในช่องหมายเหตุของ A จึงเขียนเป็น `"กลุ่ม ""A"", ชั้น 1"` เครื่องหมายจุลภาคด้านในอยู่ในเซลล์เดิม ตัวช่วยเติม BOM ที่ต้นไฟล์สำหรับข้อความ UTF-8 และทำให้ค่าที่มีลักษณะเป็นสูตรถูกเปิดเป็นข้อความในโปรแกรมตารางคำนวณ [การเข้ารหัส CSV และการป้องกันการอ่านเป็นสูตร](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/export.ts#L20-L41)

หน้า Export สร้าง CSV และเริ่มดาวน์โหลดในเบราว์เซอร์ สำหรับ PDF ปุ่มเปิดหน้าพิมพ์ของเบราว์เซอร์ ซึ่งผู้ใช้บันทึกเป็น PDF ได้ อีกเส้นทางหนึ่งคือ `POST /api/event/analytics/export` ที่ทำงานผ่านบริการ Analytics และคืน JSON ที่มี `content`, `mime` และ `filename` ค่า `format=csv` ให้ข้อความ CSV ส่วน `format=pdf` ให้ HTML สำหรับพิมพ์ [การดาวน์โหลด CSV ในเบราว์เซอร์](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/export.ts#L43-L54) · [การเปิดหน้าพิมพ์](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ExportsView.tsx#L99-L105) · [โครงสร้างผลของ Analytics Export API](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/event/analytics/export/route.ts#L33-L54)

อ่านต่อ [Submission Data](Submission-Data) · [Analytics](Analytics) · [Event Dashboard & Reporting](Event-Dashboard-and-Reporting)
