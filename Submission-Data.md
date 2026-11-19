# Submission Data

ทีมงานเปิด `/event/responses` เพื่อดูว่าแต่ละรายการส่งตอบคำถาม «ช่วงกิจกรรม» ว่าอะไร และตอบครบตามข้อบังคับหรือยัง หน้านี้ใช้ผลจาก `GET /api/event/data` เช่นเดียวกับ Dashboard แต่แสดงเป็นตารางตามรายการส่ง พฤติกรรมรายงานด้านล่างอ้างอิง `dev` ที่ `b0e0296` [การโหลดข้อมูลจาก Reporting API](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/hooks/useEventReporting.ts#L26-L39) · [การเลือกแถวในหน้ารายการส่ง](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ResponsesView.tsx#L40-L78)

## กติกาและลำดับงาน

บริการอ่านฟอร์มที่ผู้ใช้มีสิทธิ์ในอีเวนต์ของตน แล้วเก็บเฉพาะฟอร์มที่ยังใช้งานและ Submission ที่สถานะเป็น `submitted` ไม่มีเวลาลบ และมีเวลาส่งที่อ่านได้ จากนั้นเชื่อมคำตอบและตัวเลือก ปิดบังค่าที่เข้าข่ายข้อมูลส่วนบุคคล และเรียงจากเวลาส่งล่าสุด ตารางฝั่งเบราว์เซอร์ค้นจากรหัส Submission และค่า `respondent` ที่ BFF ส่งมา ค่า `respondent` เป็น `••••` เมื่อพบคำตอบข้อความสั้นที่เข้าข่ายข้อมูลส่วนบุคคล ถ้าไม่พบ ระบบใช้แปดอักขระแรกของรหัส Submission [การจำกัดฟอร์มและ Submission](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L176-L225) · [การปิดบังค่าคำตอบ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L143-L150) · [การตั้งค่า respondent และเรียงแถว](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L362-L394) · [การค้นหาฝั่งหน้าจอ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/reports/ResponsesView.tsx#L63-L78)

## โครงสร้างข้อมูล

DBML แสดงว่า Form มีหลาย Submission และ Submission มีหลาย Answer แต่ละ Answer อ้างฟิลด์หนึ่งรายการ คำตอบที่เป็นข้อความ ตัวเลข บูลีน วันที่ หรือเวลาเก็บตามชนิด ส่วนคำตอบแบบเลือกอ้าง Option ผ่านตารางกลาง `answer_option_selections` ที่เชื่อม `answer_id` กับ `option_id` [Submission และ Answer ใน DBML](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/schema.dbml#L437-L497) · [ตารางกลางของตัวเลือก](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/schema.dbml#L500-L509)

```mermaid
erDiagram
    FORM ||--o{ SUBMISSION : contains
    FORM ||--o{ FIELD : defines
    SUBMISSION ||--o{ ANSWER : records
    FIELD ||--o{ ANSWER : identifies
    FIELD ||--o{ OPTION : offers
    ANSWER ||--o{ SELECTION : selects
    OPTION ||--o{ SELECTION : references
```

BFF ประกอบข้อมูลเหล่านี้เป็น `ResponseRow` สำหรับหน้าจอ แต่ละแถวมี `formId`, เวลาส่ง, `complete` และ `answers` พร้อม `fieldId`, `label` และค่าที่แสดงได้ ข้อความพยายามใช้ภาษาที่ขอก่อน ตามด้วยภาษาเริ่มต้นของอีเวนต์และคำแปลแรกที่มี [ชนิด ResponseRow](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/types/event/reporting.ts#L7-L20) · [ลำดับการเลือกคำแปล](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L298-L304) · [ค่าที่ส่งเข้า DTO](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L373-L394)

## อัลกอริทึมรวมแถวและตรวจความครบ

1. เริ่มจาก Submission หนึ่งรายการ แล้วเลือกเฉพาะคำตอบที่ `field_id` เป็นฟิลด์ของฟอร์มนั้น
2. สำหรับคำถามแบบเลือก รวบรวม `option_id` ของ Answer ลง `Set` แล้วจับคู่กับตัวเลือกของฟิลด์เดียวกัน เช่น แถว A มี Answer ของ `field-session` ที่เชื่อม `opt-morning` แม้รายการอ้างถึงรหัสนี้ซ้ำ `Set` เก็บเพียงรหัสเดียว จึงแสดง «รอบเช้า» ครั้งเดียว
3. คำนวณ `complete` โดยตรวจว่าทุกฟิลด์ Required มี Answer ที่มีค่า ค่า `0` และ `false` นับว่ามีค่าเพราะตรวจชนิดของตัวเลขและบูลีนโดยตรง หากไม่มีฟิลด์ Required เงื่อนไข `every` ให้ผลจริง [การจับคู่ฟิลด์และตัวเลือก](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L306-L346) · [สูตร complete](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L373-L384)

ตัวอย่าง หากฟอร์มกำหนดให้ตอบช่วงกิจกรรมและคะแนน ผู้ตอบ A เลือก «รอบเช้า» และให้คะแนน `0` ถือว่าตอบครบ หากผู้ตอบ B เลือก «รอบบ่าย» และไม่มีคำตอบคะแนน จะยังเห็นรายการ B ในรายงานแต่ `complete` เป็น `false` รายงานฝั่งเซิร์ฟเวอร์แทนค่าฟิลด์ส่วนบุคคลด้วย `••••` และตัดรายละเอียดตัวเลือกของฟิลด์ที่ต้องปิดบังออกจาก DTO [นโยบายฟิลด์ส่วนบุคคล](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/dashboard-policy.ts#L23-L39) · [การแทนค่าที่ส่งต่อ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L143-L169) · [การซ่อนรายละเอียดตัวเลือก](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L348-L359) · [เทสต์เรื่องคะแนนศูนย์ ความครบ และการปิดบัง](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/tests/event-reporting.cjs#L248-L262)

ตัวอย่างในหน้านี้สมมติว่ามี Submission อยู่แล้วใน Mock API การกดส่งบนฟอร์มสาธารณะที่ `feature/event-setup` `e38704a` ตรวจความพร้อมอีกครั้งและแสดงผลแบบเดโม คำตอบอยู่ในแท็บและขั้นตอนนี้ยังไม่มีการเขียน Submission [การอ่านรายการส่งใน Reporting](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L201-L225) · [การส่งแบบสาธิตบนหน้าสาธารณะ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/participant/forms/PublicParticipantForm.tsx#L96-L124)

อ่านต่อ [Analytics](Analytics) · [Export](Export) · [Participant](Participant) · [Schema Guide](Schema-DBML)
