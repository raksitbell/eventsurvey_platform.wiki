# EventSurvey Platform — Documentation Wiki

ยินดีต้อนรับสู่ Wiki ของโปรเจกต์ **EventSurvey Platform** (Event & Survey Management Platform)

## โครงสร้างข้อมูล (Data Structure)
- [Schema Guide](Schema-DBML) — หน้าที่ของตาราง ความสัมพันธ์ และกฎข้อมูล
- [Public Database Diagram](https://dbdiagram.io/d/eventsurvey_platform-system-diagram-6ad97841f65bbc60f6fafa5d) — ดูความสัมพันธ์แบบ Interactive
- [Source DBML](https://github.com/raksitbell/eventsurvey_platform/blob/dev/schema.dbml) — ไฟล์ต้นทางใน Repository

## สถาปัตยกรรม Frontend และการพัฒนา (Frontend Architecture)
- [Event Dashboard & Reporting Architecture](Event-Dashboard-and-Reporting) — โครงสร้างคอมโพเนนต์ `src/components/event/`, ระบบแดชบอร์ด 3×3 Builder, การลากวาง 2 มิติ และระบบรายงาน

> `schema.dbml` เป็น Logical Data Model สำหรับสื่อสารและออกแบบข้อมูล ไม่ใช่ Database Migration หรือสัญญา Mock API ปัจจุบัน
