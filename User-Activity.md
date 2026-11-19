# User Activity

ถ้าผู้ดูแลอยากย้อนดูว่าใครแก้ฟอร์มในเดือนหนึ่ง เขาเปิดหน้า User Activity แล้วเลือกอีเวนต์ ผู้ดำเนินการ หรือประเภทกิจกรรมตามขอบเขตของหน้าที่เปิด หน้านี้อ้างสาขา **`feature/user-activity` ที่ commit `f991288`** ข้อมูลกิจกรรมมาจาก fixture ส่วนการเชื่อม Audit API ยังอยู่ในแผน [PR #68 และแผนเชื่อม API](https://github.com/raksitbell/eventsurvey_platform/pull/68) · [จุดโหลดข้อมูลต้นแบบ](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/components/activity/UserActivityPage.tsx#L8-L29)

## กติกา

| หน้า | ขอบเขตข้อมูลตัวอย่าง |
| --- | --- |
| `/admin/activity` | Platform Admin เห็นกิจกรรมจากอีเวนต์ตัวอย่างทั้งหมด และเลือกอีเวนต์ได้ |
| `/event/activity` | Event Owner หรือ Sub User ที่เข้าถึง workspace เห็นกิจกรรมในขอบเขตอีเวนต์ของ workspace และกรองตามผู้ดำเนินการได้ |

หน้า workspace ใช้ข้อมูลอีเวนต์จากเส้นทางเดิม จากนั้นเลือกชุดกิจกรรมตัวอย่างตาม ID ถ้าชุด fixture ไม่มี ID นั้น ระบบนำกิจกรรมตัวอย่างอีกชุดมาแทนด้วย ID ของ workspace เพื่อให้ลองดูหน้าจอได้ [Platform Activity](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/app/%5Blocale%5D/%28admin%29/admin/activity/page.tsx#L1-L5) · [Event Activity](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/app/%5Blocale%5D/%28event%29/event/activity/page.tsx#L1-L5) · [การเลือก fixture](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/services/activity/mock.ts#L322-L337)

## ลำดับงาน

```mermaid
flowchart TD
    A{"เปิดหน้า Activity จากพื้นที่ใด"}
    A -->|Platform| B["โหลดกิจกรรมตัวอย่างทั้งหมด"]
    A -->|Workspace| C["อ่านอีเวนต์ที่ได้รับมอบหมาย"]
    C --> M{"มี workspace ที่โหลดสำเร็จ?"}
    M -->|มี| D["ใช้กิจกรรมของอีเวนต์หรือ fixture สำรอง"]
    M -->|ไม่มีหรือโหลดไม่สำเร็จ| X["แสดงข้อความตามสถานะ workspace"]
    B --> E["สรุปยอดตามขอบเขตอีเวนต์"]
    D --> E
    B --> F["กรองและเรียงรายการ"]
    D --> F
    F --> G["ตัดช่วงของหน้าปัจจุบัน"]
```

การ์ดสรุปนับจากขอบเขตอีเวนต์ที่เลือก ส่วนตารางใช้ทุกตัวกรองและกลับหน้าแรกเมื่อเปลี่ยนตัวกรอง เมื่อเปิดโปรไฟล์ ระบบเริ่มจากขอบเขตอีเวนต์เดียวกับการ์ดสรุป แล้วเลือกกิจกรรมตาม ID ของผู้ดำเนินการ จึงยังแสดงกิจกรรมของบุคคลนั้นในอีเวนต์ได้แม้ตารางกำลังกรองเดือนหรือประเภทกิจกรรม [เงื่อนไขแสดงหน้า Workspace](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/components/event/setup/EventSetupBoundary.tsx#L19-L49) · [ขอบเขต ตัวกรอง และการแบ่งหน้า](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/components/activity/UserActivityPage.tsx#L55-L83) · [ขอบเขตโปรไฟล์](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/components/activity/UserActivityPage.tsx#L158-L165) · [การเลือกกิจกรรมของผู้ดำเนินการ](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/components/activity/ActivityProfileDialog.tsx#L35-L48)

## โครงสร้างข้อมูล

| ชุดข้อมูล | คีย์และหน้าที่ |
| --- | --- |
| `ActivityEvent` | `id` เชื่อมไปยังชื่ออีเวนต์ |
| `ActivityActor` | `id` เชื่อมไปยังชื่อและประเภทผู้ดำเนินการ |
| `ActivityRecord` | `eventId`, `actorUserId`, `actionType`, `entityType` และ `occurredAt` สำหรับค้น กรอง และเรียง ส่วน `changedFields` และ `syntheticDiffs` ใช้แสดงฟิลด์และค่าตัวอย่างก่อน–หลัง |

[ชนิดข้อมูล User Activity](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/types/activity.ts#L30-L74)

## วิธีกรองและนับ

1. ตัดช่องว่างจากคำค้น ปรับอักขระให้เทียบกันได้ด้วย Unicode NFKC แล้วแปลงตัวพิมพ์เล็กตามภาษา ใช้ `Map` ค้นชื่ออีเวนต์และผู้ดำเนินการจาก ID เพื่อเทียบกับคำค้นร่วมกับป้ายกำกับที่แปลแล้ว
2. กรองอีเวนต์ ผู้ดำเนินการ และประเภทกิจกรรมตามค่าที่เลือก หากกรองเดือน ให้เทียบกับเดือนตามเวลา `Asia/Bangkok`
3. เรียงเวลาล่าสุดก่อน ถ้าเวลาเท่ากันให้เทียบ ID แล้วตัดรายการช่วง `(page - 1) * pageSize` ถึงก่อน `page * pageSize`
4. สำหรับการ์ดสรุป ใช้ `Set` เพื่อให้แต่ละ Event ID และ Actor ID ถูกนับเพียงครั้งเดียว และเพิ่มตัวนับของแต่ละประเภทกิจกรรมตามจำนวนรายการ

ตัวอย่างสมมติ `2026-02-28T17:00:00Z` คือเวลาเที่ยงคืนวันที่ 1 มีนาคมในกรุงเทพฯ การเลือกเดือนมีนาคมจึงรวมรายการนั้น แม้ข้อความ ISO ฝั่ง UTC จะแสดงวันที่ในเดือนกุมภาพันธ์ [ตัวกรองและการเรียง](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/services/activity/mock.ts#L339-L395) · [วิธีสรุปยอด](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/src/services/activity/mock.ts#L398-L415) · [เทสต์กรองเดือนตามเวลาไทย](https://github.com/raksitbell/eventsurvey_platform/blob/f9912881671829120db273138b29de9306b3e765/tests/user-activity.cjs#L152-L175)

อ่านต่อ [Platform Overview](Platform-Overview) · [Event Team](Event-Team) · [Schema Guide](Schema-DBML)
