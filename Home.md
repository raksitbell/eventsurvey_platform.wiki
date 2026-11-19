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

## โค้ดแต่ละชั้นทำอะไร

```mermaid
flowchart TD
    UI["หน้าจอ Platform หรือ Event"] --> BFF["Route Handler /api"]
    BFF --> Service["Service ตรวจเงื่อนไขและประกอบข้อมูล"]
    Service --> Mock["Mock API"]
    Setup["หน้าตั้งค่า Event และ Branding"] --> Local["Draft และ snapshot ใน LocalStorage"]
    Setup --> BFF
    Public["หน้า Public Event"] --> Service
```

**BFF** คือ API ของแอปที่อยู่ระหว่างหน้าจอกับแหล่งข้อมูล ตัวอย่างเช่น หน้า Submission Data เรียก `/api/event/data` และ Route Handler ส่งงานให้ Reporting Service ส่วนหน้า Public Event โหลดผ่าน service ฝั่งเซิร์ฟเวอร์ของ Next.js ข้อมูล Draft และ snapshot ของ Event Setup อยู่ในเบราว์เซอร์ ขณะที่ Builder ที่เปิดจาก Setup ใช้ Form API เดิม [Route Handler รายงาน](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/event/data/route.ts#L1-L6) · [หน้า Public Event](https://github.com/raksitbell/eventsurvey_platform/blob/e38704a5b4e9d7e0689339fcc56e3912510a1011/src/app/%5Blocale%5D/%28participant%29/event/%5BeventSlug%5D/page.tsx#L1-L29) · [Event Setup](Event-Setup)

## เวอร์ชันที่ใช้อ้างอิง

| แหล่งโค้ด | หัวข้อที่ใช้ |
| --- | --- |
| `dev` · `b0e0296` | พฤติกรรมบนสาขาหลัก เช่น Platform Overview, Form Builder, Dashboard, รายงาน และ LCD |
| `feature/event-setup` บน GitHub · `e38704a` | Event Team, Event Setup, Branding, QR และ Participant รวมถึงกติกา Survey ที่เพิ่มในสาขานี้ |
| `feature/user-activity` · `f991288` | ต้นแบบ User Activity ระดับ Platform และ Event ที่อ่านข้อมูลจาก fixture อยู่ระหว่างรีวิวใน [PR #68](https://github.com/raksitbell/eventsurvey_platform/pull/68) |
| `feature/event-setup` ในเครื่อง · `f8c988f` | ส่วนเพิ่มเติมของ Event Creation สำหรับการกู้คืนเมื่อบันทึกไม่ครบ |

ลิงก์โค้ดที่มีบน GitHub ผูกกับ commit ที่ตรวจแล้ว ส่วนโค้ดในเครื่องระบุ commit เต็มและตำแหน่งไฟล์ไว้ในหน้าที่อ้างถึง [สาขาหลักที่อ้างอิง](https://github.com/raksitbell/eventsurvey_platform/tree/b0e029640e4821fd742713c83f4f948ff01253df) · [สาขา Event Setup ที่อ้างอิง](https://github.com/raksitbell/eventsurvey_platform/tree/e38704a5b4e9d7e0689339fcc56e3912510a1011)

## เอกสารอ้างอิงกลาง

- **Schema Guide** อธิบายตาราง ความสัมพันธ์ และข้อกำหนดในแบบจำลองข้อมูลเชิงตรรกะ ส่วนสัญญาที่แอปใช้อ่านจาก TypeScript types และ service ในแต่ละหน้า [Schema Guide](Schema-DBML) · [แผนภาพฐานข้อมูล](https://dbdiagram.io/d/eventsurvey_platform-system-diagram-6ad97841f65bbc60f6fafa5d) · [ไฟล์ DBML](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/schema.dbml)
- **Dashboard Architecture** อธิบายคอมโพเนนต์ของ Builder กริด การลากวาง และหน้ารายงาน [Event Dashboard & Reporting Architecture](Event-Dashboard-and-Reporting)
