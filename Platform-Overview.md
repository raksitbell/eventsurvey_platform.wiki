# Platform Overview

เมื่อ Platform Admin เปิด `/admin` เพื่อดูว่าแพลตฟอร์มมีอีเวนต์เปิดอยู่กี่งานและงานใดได้คำตอบมากที่สุด หน้า Overview รับค่าที่ Backend for Frontend (BFF) คำนวณไว้แล้วจาก Mock API ตัวอย่างในหน้านี้อิง `dev` commit `b0e0296` [หน้า Admin](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28admin%29/admin/page.tsx#L1-L6) · [Overview API](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/admin/overview/route.ts#L7-L20)

## กติกา

| คำถาม | วิธีนับ |
| --- | --- |
| อีเวนต์ ฟอร์มลงทะเบียน และ Survey ที่เปิดอยู่ | นับรายการสถานะ `open` โดยตัดฟอร์มที่มี `deleted_at` ออกก่อน |
| ผู้ใช้ที่ใช้งานอยู่ | ตัดบัญชีที่มี `removed_at` ออก แล้วนับบัญชีสถานะ `active` |
| อีเวนต์ที่ได้คำตอบมากที่สุด | นับแถว Submission สถานะ `submitted` ที่จับคู่กับฟอร์มซึ่งยังไม่ถูกลบ เรียงจากมากไปน้อยและเลือกสูงสุด 5 อีเวนต์ที่มียอดมากกว่า 0 |
| Recent Activity | เรียงอีเวนต์ตาม `updated_at` และเลือกสูงสุด 8 รายการ โดยสร้างป้ายจากสถานะอีเวนต์ ส่วน [User Activity](User-Activity) ในสาขาเฉพาะใช้ชุดกิจกรรมจำลองแยกต่างหาก |

[ตัวกรองและตัวนับ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview.ts#L109-L139) · [ค่าคงที่ Top Events](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview.ts#L22-L25) · [Recent Activity และ Metrics](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview.ts#L184-L217)

## ลำดับงาน

```mermaid
flowchart TD
    A["หน้า Overview ขอข้อมูลพร้อมภาษา"] --> B{"ผ่านการตรวจ session ของ Platform Admin?"}
    B -->|ไม่ผ่าน| X["หยุดคำขอและตอบข้อผิดพลาด"]
    B -->|ผ่าน| C["เลือกภาษาและอ่านข้อมูลจาก Mock API พร้อมกัน"]
    C --> D{"อ่านข้อมูลหลักครบหรือไม่"}
    D -->|ครบ| E["จับคู่รหัส กรอง นับ และจัดอันดับ"]
    D -->|ไม่ครบ| F["BFF ตอบ 502"]
    E --> G["ส่ง Metrics และข้อมูลกราฟให้หน้า Overview"]
```

ข้อมูลหลักคือ Users, Events, Forms และ Submissions ถ้าชุดใดอ่านไม่ได้ BFF ตอบ `502` เพื่อให้หน้าจอแยกความผิดพลาดออกจากข้อมูลว่างที่อ่านสำเร็จ บริการอ่านคำแปลพร้อมกันด้วย หากอ่านคำแปลไม่ได้หรือไม่มีชื่อของอีเวนต์ จะใช้ slug [คำขอจากหน้า Overview](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/admin/overview/PlatformOverview.tsx#L29-L60) · [การโหลดข้อมูลและเงื่อนไขข้อผิดพลาด](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview.ts#L85-L111) · [ชื่ออีเวนต์](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview.ts#L131-L140) · [การตอบกลับ API](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/admin/overview/route.ts#L7-L20)

## โครงสร้างข้อมูลและวิธีคำนวณ

Submission มี `form_id` ส่วน Form มี `event_id` บริการสร้าง `formById` ซึ่งเป็น `Map` สำหรับค้นฟอร์มตาม ID และ `responseCountByEvent` สำหรับสะสมยอดตาม ID อีเวนต์ จึงค้นฟอร์มได้โดยตรงในแต่ละรอบ ลองสมมติว่างาน A มีฟอร์ม `F1` กับ `F2` และงาน B มี `F3` หาก `F1` และ `F2` มีคำตอบที่ส่งแล้วอย่างละ 1 แถว ส่วน `F3` มีเพียง Draft ผล Top Events จะมีงาน A ที่ยอด 2 งาน B มียอด 0 จึงถูกตัดออกก่อนจัดอันดับ [การจับคู่และสะสมยอด](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview.ts#L109-L140) · [การเรียงอันดับ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview-helpers.ts#L36-L45)

กราฟรายเดือนใช้คีย์ `YYYY-MM` ตาม UTC และเริ่มตัวนับของแต่ละเดือนที่ 0 ส่วนแนวโน้มใช้จุดย้อนหลังสูงสุด 3 จุดหาเส้นตรงด้วยวิธีกำลังสองน้อยที่สุด แล้วปัดผลให้เป็นจำนวนเต็มที่ไม่ต่ำกว่า 0 เช่น เมื่อสามเดือนล่าสุดเป็น 2, 4 และ 6 เส้นมีความชัน 2 จึงได้ประมาณการเดือนถัดไปเป็น 8 [การจัดกลุ่มตามเดือน](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview.ts#L33-L64) · [สูตรประมาณการ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/admin/overview-helpers.ts#L9-L34)

อ่านต่อ [Event Creation](Event-Creation) · [Analytics](Analytics) · [Schema Guide](Schema-DBML)
