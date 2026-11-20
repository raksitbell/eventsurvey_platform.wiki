# EventSurvey Platform Code Wiki

คู่มือนี้อธิบายว่า EventSurvey ทำงานอย่างไร ตั้งแต่การสร้างอีเวนต์และกำหนดสิทธิ์ ไปถึงการตั้งค่าฟอร์ม แสดงหน้าให้ผู้เข้าร่วม และประมวลผลรายงาน แต่ละหน้ามีตัวอย่างข้อมูลสมมติและแหล่งอ้างอิงสำหรับตามรอยโค้ด

## สารบัญ

| หมวด | อ่านตามลำดับ |
| --- | --- |
| **Platform Administration** | [Platform Overview](Platform-Overview) · [Event Creation](Event-Creation) · [User Activity](User-Activity) |
| **User Management & Permissions** | [Event Team](Event-Team) · [Add Event Admin](Add-Event-Admin) · [Role Permissions](Role-Permissions) |
| **Form Management** | [Registration Builder](Registration-Builder) · [Survey Builder](Survey-Builder) · [Form Preview](Form-Preview) |
| **Dashboard & Reports** | [Analytics](Analytics) · [Submission Data](Submission-Data) · [Export](Export) |
| **Event Setup & Participant Experience** | [Event Setup](Event-Setup) · [Branding](Branding) · [LCD](LCD) · [QR Code](QR-Code) · [Participant](Participant) |
| **การส่งมอบและบทเรียน** | [Retrospective · 20 พฤศจิกายน 2026](Retrospective-2026-11-20) · [ขอบเขตงานของทีมและภาพตาม revision](Team-Responsibilities) |

## จากร่างของผู้จัดไปถึงหน้าผู้เข้าร่วม

เมื่อผู้จัดบันทึกสีและแบนเนอร์ หน้า Setup ส่งร่างพร้อมเลข revision ไปยัง API ของแอป (BFF) การบันทึกร่างที่มีการเปลี่ยนแปลงจะตรวจ revision ก่อนเขียน เมื่อผู้จัดยืนยัน Publish เซิร์ฟเวอร์ตรวจความพร้อมและบันทึก snapshot ของรายละเอียด Branding และฟอร์ม หน้าอีเวนต์สาธารณะใช้ข้อมูลที่เผยแพร่แล้ว จึงเปิดจากอีกเบราว์เซอร์ได้ [การบันทึกร่าง](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/setup.ts#L131-L155) · [การสร้าง snapshot](https://github.com/raksitbell/eventsurvey_platform/blob/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b/src/services/event/setup.ts#L398-L429) · [หน้า Participant](Participant)

```mermaid
flowchart TD
    Editor["ผู้จัดบันทึกร่างหรือยืนยัน Publish"] --> API["Event Setup API"]
    API --> Rules["ตรวจสิทธิ์และเงื่อนไขของคำขอ"]
    Rules -->|บันทึกร่างสำเร็จ| Draft["ร่างของอีเวนต์พร้อม revision"]
    Rules -->|เผยแพร่สำเร็จ| Snapshot["Snapshot บนเซิร์ฟเวอร์"]
    Snapshot --> Public["หน้าอีเวนต์และฟอร์มของผู้เข้าร่วม"]
    Rules -->|ตรวจไม่ผ่าน| Error["แจ้งข้อผิดพลาดให้ผู้จัด"]
```

บน `dev` เบราว์เซอร์ส่งไฟล์รูปเข้า Private Vercel Blob โดยตรง แล้ว API ยืนยันไฟล์ก่อนส่ง URL ของแอปให้บันทึกในร่าง ส่วน LocalStorage ใช้สำหรับกู้ข้อมูลเดิมและเก็บรูปที่เข้าเงื่อนไขเมื่ออัปโหลดล้มเหลว ดูเส้นทางเมื่อบันทึกสำเร็จและเมื่อต้องลองใหม่ใน [Branding](Branding) · [Event Setup](Event-Setup)

## อ่านหลักฐานตามรุ่น

| รุ่น ณ 20 พฤศจิกายน 2026 | เรื่องที่ตรวจได้ |
|---|---|
| `main@efdb0e5` | สาขาเริ่มต้นของ repository มี Event Setup แบบบันทึกบนเซิร์ฟเวอร์ ฟอร์มผู้เข้าร่วม และ User Activity ที่อ่าน audit log แล้ว [ซอร์สของ main](https://github.com/raksitbell/eventsurvey_platform/tree/efdb0e5653f6f5511ff1b0e467e6bd2b5116338b) |
| `dev@08885a8` | รวม Private Vercel Blob และการกู้จากข้อผิดพลาดขณะอัปโหลดแล้ว CI และ Vercel Preview ผ่านที่ commit นี้ งานเตรียม store และตรวจรูปเดิมก่อนขึ้น Production ติดตามใน Retrospective [ผล CI](https://github.com/raksitbell/eventsurvey_platform/actions/runs/44690458139) · [Retrospective](Retrospective-2026-11-20) |

คู่มือบางหน้าและภาพย้อนหลังอธิบายระบบ ณ commit ที่ระบุในหน้านั้น ใช้ลิงก์ซอร์สที่กำกับเมื่อต้องเทียบพฤติกรรมข้ามรุ่น [ประวัติการรวมงาน](https://github.com/raksitbell/eventsurvey_platform/pulls?q=is%3Apr+is%3Amerged)

## เอกสารอ้างอิงกลาง

- **Schema Guide** อธิบายตาราง ความสัมพันธ์ และข้อกำหนดในแบบจำลองข้อมูลเชิงตรรกะ ส่วนสัญญาที่แอปใช้อ่านจาก TypeScript types และ service ในแต่ละหน้า [Schema Guide](Schema-DBML) · [แผนภาพฐานข้อมูล](https://dbdiagram.io/d/eventsurvey_platform-system-diagram-6ad97841f65bbc60f6fafa5d) · [ไฟล์ DBML](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/schema.dbml)
- **Dashboard Architecture** อธิบายคอมโพเนนต์ของ Builder กริด การลากวาง และหน้ารายงาน [Event Dashboard & Reporting Architecture](Event-Dashboard-and-Reporting)
