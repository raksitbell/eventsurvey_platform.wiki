# Participant

สมมติผู้จัดตรวจข้อมูลงานก่อนแชร์ และผู้เข้าร่วมเปิดลิงก์จาก QR ทั้งคู่เห็นส่วนจัดหน้าของอีเวนต์ที่ใช้ร่วมกัน แต่ข้อมูลไหลมาจากคนละทางตามขอบเขตของหน้าที่เปิด หน้านี้อ้างอิงสาขา `feature/event-setup` ที่ commit `e38704a` [โครง ParticipantEventScreen](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/participant/ParticipantEventScreen.tsx#L25-L75)

## Logic

| เส้นทาง | ข้อมูลที่ใช้และพฤติกรรม |
| --- | --- |
| `/preview/event` | ผ่านตัวตรวจการเข้าถึงพื้นที่ Event โหลด workspace จาก BFF แล้วประกอบข้อมูลตั้งค่าในเบราว์เซอร์ตามสิทธิ์ เปิดดูเดสก์ท็อปหรือมือถือแบบอ่านอย่างเดียว และกลับไปที่ Branding หรือ Publish |
| `/event/[eventSlug]` | หน้า Public อ่านอีเวนต์ตาม slug ฝั่งเซิร์ฟเวอร์ แล้วประกอบคำแปล แบนเนอร์ และลิงก์ฟอร์ม หาก slug ไม่พบอีเวนต์ที่แสดงได้จะคืนหน้า 404 |
| `/event/[eventSlug]/register` และ `/event/[eventSlug]/survey` | เปิดฟอร์มตามชนิดและสถานะที่เซิร์ฟเวอร์คำนวณ เมื่อกดส่งผ่านการตรวจช่องกรอกในเบราว์เซอร์ ระบบขอตรวจความพร้อมอีกครั้งแล้วแสดงผลแบบเดโม |

[เส้นทาง Preview และตัวเลือกที่รับ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/%5Blocale%5D/%28participant%29/preview/event/page.tsx#L12-L25) · [โหลด workspace และข้อมูลในเบราว์เซอร์](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/hooks/useEventWorkspace.ts#L27-L47) · [องค์ประกอบ Preview แบบอ่านอย่างเดียว](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/participant/ParticipantEventPreviewPanel.tsx#L33-L54) · [เส้นทาง Public Event](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/%5Blocale%5D/%28participant%29/event/%5BeventSlug%5D/page.tsx#L11-L28) · [การตรวจความพร้อมตอนกดส่ง](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/participant/forms/PublicParticipantFormPage.tsx#L12-L33)

## Flow

```mermaid
flowchart TD
    Preview["เปิด Preview หลังตรวจสิทธิ์"] --> Local["โหลด workspace และร่างในเครื่อง"]
    Public["เปิด URL งาน"] --> Server["เซิร์ฟเวอร์อ่าน Mock API"]
    Local --> Screen["แสดง Preview แบบอ่านอย่างเดียว"]
    Server -->|ไม่พบงาน| NotFound["หน้า 404"]
    Server -->|พบงาน| Live["แสดงงานและลิงก์ที่แชร์ได้"]
    Live -->|เปิดลิงก์| Form["เซิร์ฟเวอร์ตรวจสถานะฟอร์ม"]
    Form -->|ไม่เปิด| Status["แสดงสถานะฟอร์ม"]
    Form -->|เปิด| Answers["กรอกและตรวจคำตอบ"]
    Answers -->|ไม่ผ่าน| Invalid["เลื่อนไปข้อที่ผิดข้อแรก"]
    Answers -->|ผ่าน| Recheck["เซิร์ฟเวอร์ตรวจซ้ำ"]
    Recheck -->|ยังเปิด| Done["แสดงผลสำเร็จแบบเดโม"]
    Recheck -->|สถานะเปลี่ยน| Status
    Recheck -->|เรียกล้มเหลว| Retry["แจ้งปัญหาและเก็บคำตอบ"]
```

หน้า Public ส่ง slug ให้บริการค้นหาอีเวนต์ แล้วเลือกคำแปลทั้งชุดตามลำดับ ภาษาที่ร้องขอ → ภาษาเริ่มต้นของอีเวนต์ → คำแปลรายการแรก เมื่อไม่มีชื่อจากคำแปล ระบบใช้ slug เป็นชื่อสำรอง การกดส่งในฟอร์มเดโมใช้ Server Action เพื่อตรวจสถานะอย่างเดียว ถ้าอีเวนต์หรือฟอร์มเข้าถึงไม่ได้แล้ว การตรวจซ้ำจะคืน `unavailable` คำตอบอยู่ใน React state ของแท็บและถูกล้างเมื่อได้รับผลตรวจ หากเรียกตรวจล้มเหลว ระบบแจ้งข้อผิดพลาดและคงคำตอบเดิม รายงานอ่านรายการ Submission ที่มีอยู่ใน Mock API แยกจากขั้นนี้ [ประกอบข้อมูลหน้าสาธารณะ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L151-L208) · [ผลตรวจเมื่อฟอร์มเข้าถึงไม่ได้](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/participant/forms/PublicParticipantFormPage.tsx#L16-L24) · [การตรวจคำตอบและผลจาก Server Action](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/participant/forms/PublicParticipantForm.tsx#L96-L130) · [บริการอ่าน Submission สำหรับรายงาน](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L218-L256)

## Data Structure

ผล `PublicForm` ใช้ `status` เป็นตัวบอกชนิดของข้อมูล เมื่อเป็น `open` ผลมี `form` ซึ่งประกอบด้วยหัวฟอร์ม ชนิด และคำถาม ส่วนผลประเภท `scheduled`, `restricted`, `unavailable`, `closed` และ `full` ส่งเฉพาะสถานะ คอมโพเนนต์ฝั่งเบราว์เซอร์ใช้รหัสคำถามเป็นคีย์ของออบเจ็กต์คำตอบและข้อผิดพลาด จึงจับคู่ข้อผิดพลาดกับช่องเดิมได้แม้ผู้ใช้แก้เพียงข้อเดียว [ชนิด PublicForm](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/types/event/public-event.ts#L25-L35) · [ผลลัพธ์ของบริการ Public Form](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L337-L341) · [การเก็บคำตอบและข้อผิดพลาดตามรหัส](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/components/event/participant/forms/PublicParticipantForm.tsx#L37-L77)

## Algorithm

เมื่อเปิดฟอร์ม เซิร์ฟเวอร์ประเมินผลตามลำดับนี้ โดยเงื่อนไขที่ตรงก่อนเป็นผลที่ผู้ใช้เห็น [ลำดับผลลัพธ์และตัวนับความจุ](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L275-L341)

| ขั้น | เงื่อนไข | ผล |
| --- | --- | --- |
| 1 | ไม่พบอีเวนต์ที่แสดงได้ หรืออีเวนต์ไม่ได้เปิดใช้ฟอร์มชนิดนี้ | 404 |
| 2 | อีเวนต์ยัง Scheduled | `scheduled` |
| 3 | Registration ของอีเวนต์ Private หรือ Survey แบบ `registered_only` | `restricted` |
| 4 | ไม่มีนิยามฟอร์มที่เข้าเกณฑ์ | `unavailable` |
| 5 | ฟอร์มปิดหรือถึงเวลาปิดแล้ว รวมถึง Registration ที่งานจบ | `closed` |
| 6 | ฟอร์มยัง Scheduled หรือยังไม่ถึงเวลาเปิด | `scheduled` |
| 7 | ฟอร์มหยุดชั่วคราว | `unavailable` |
| 8 | จำนวน Submission สถานะ `submitted` ถึงความจุที่กำหนด | `full` |
| 9 | ผ่านเงื่อนไขข้างต้น | `open` พร้อมข้อมูลฟอร์ม |

ตัวอย่างฟอร์มที่ยังเปิดตามเวลามีความจุ 2 ที่ ถ้า Mock API มีรายการ `submitted` ของฟอร์มนั้น 2 แถว ระบบให้ผล `full` ถ้ามี 1 แถวและผ่านกติกาก่อนหน้า ระบบให้ผล `open` การตรวจนี้อ่านจำนวนที่มีใน Mock API ส่วนผลกดส่งแบบเดโมยังรอการเชื่อมบันทึก Submission [นับรายการ submitted ตาม form_id](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/services/event/public-event.ts#L314-L339) · [ทดสอบเต็มความจุและ Survey หลังจบงาน](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/tests/event-share-links.cjs#L199-L241)

ดูต่อ [Event Setup](Event-Setup) · [Form Preview](Form-Preview) · [QR Code](QR-Code) · [Submission Data](Submission-Data)
