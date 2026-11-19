# Analytics

ผู้จัดงานเปิด `/event/dashboard` เพื่อดูว่าผู้ตอบเลือก «รอบเช้า» และ «รอบบ่าย» กี่ครั้ง ให้ Widget อ้างฟอร์มลงทะเบียนและคำถาม «ช่วงกิจกรรม» แล้วอ่านผลจากข้อมูลที่มีใน Mock API หน้านี้ยึด `dev` ที่ `b0e0296` ซึ่งพาผู้ใช้จากหน้า `/event/analytics` ไปที่ Dashboard [เส้นทาง Analytics](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28event%29/event/analytics/page.tsx#L1-L6) · [เส้นทาง Dashboard](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28event%29/event/dashboard/page.tsx#L1-L4)

## กติกาและลำดับงาน

รายงานใช้อีเวนต์ที่ผูกกับผู้ใช้ใน session ที่ตรวจแล้ว ฝั่งบริการตรวจสถานะบัญชี บทบาทในอีเวนต์ สถานะอีเวนต์ และสิทธิ์ Dashboard ก่อนกรองฟอร์มตามชนิดที่ผู้ใช้มีสิทธิ์อ่าน หน้า Dashboard ขอ `GET /api/event/data` ผ่าน hook กลาง ได้ `ReportingData` กลับมา แล้ว Widget คำนวณผลตามการตั้งค่าของตัวเอง [การขอข้อมูล](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/hooks/useEventReporting.ts#L18-L39) · [BFF](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/event/data/route.ts#L1-L6) · [การส่งผู้ใช้จาก session ไปยังบริการ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/route-context.ts#L15-L35) · [ขอบเขต Dashboard](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/dashboard-access.ts#L11-L52) · [จุดคำนวณผลใน Widget](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/builder/WidgetPreview.tsx#L45-L62)

บน commit นี้ การเปิด Dashboard ต้องมี `manage_dashboard` และอีเวนต์ต้องอยู่ใน `scheduled`, `open` หรือ `closed` ส่วนขอบเขตข้อมูล Registration และ Survey ตรวจด้วยสิทธิ์จัดการฟอร์มแต่ละประเภท [กติกาสถานะและสิทธิ์ Dashboard](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/dashboard-policy.ts#L3-L15) · [สิทธิ์รายประเภทฟอร์ม](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/dashboard-access.ts#L42-L52)

```mermaid
flowchart TD
    A["ผู้ใช้เปิด Event Dashboard"] --> B["BFF ตรวจ session และขอบเขตอีเวนต์"]
    B -->|ผ่าน| C["Reporting service อ่านฟอร์มและคำตอบจาก Mock API"]
    B -->|ไม่ผ่าน| D["หน้า Dashboard แสดงข้อผิดพลาด"]
    C --> E["ส่ง ReportingData ที่ผ่านการกรองและปิดบังข้อมูล"]
    E --> F["Widget กรองตามฟอร์มและวันเวลาไทย"]
    F --> G["คำนวณค่ารวมและจำนวนรายกลุ่ม"]
    G --> H["การ์ดใช้ค่ารวม กราฟใช้จำนวนรายกลุ่ม"]
```

## โครงสร้างข้อมูล

`DashboardWidget` เป็นการตั้งค่า เช่น `source_form_id`, `source_field_id`, ช่วงวัน และ `aggregation` ส่วน `ReportingData.responses` เป็นแถวคำตอบที่มี `formId`, `submittedAt` และรายการคำตอบตาม `fieldId` สำหรับตัวเลือกที่เปิดเผยได้ แต่ละคำตอบมี `selectedOptions` ที่เก็บทั้งรหัสและข้อความตามภาษา โครงนี้ให้ Widget ใช้ข้อมูลชุดเดียวกันได้แม้ชื่อกราฟหรือช่วงวันที่ต่างกัน [แบบข้อมูล Widget และคำตอบ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/types/event/reporting.ts#L7-L19) · [แบบข้อมูลรายงาน](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/types/event/reporting.ts#L29-L66) · [การประกอบตัวเลือกที่ส่งได้](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/reporting.ts#L319-L359)

## อัลกอริทึมกรองและรวมผล

1. เลือกคำตอบตามฟอร์มต้นทาง แล้วแปลงเวลาที่ส่งเป็นวันใน `Asia/Bangkok` เช่น `2026-11-05T18:30:00Z` นับเป็นวันที่ 6 พฤศจิกายนตามเวลาไทย ตัวกรองช่วงนับทั้งวันแรกและวันสุดท้าย [การแปลงวัน](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/widget-data.ts#L8-L16) · [การกรองฟอร์มและช่วงวัน](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/widget-data.ts#L54-L81)
2. คำนวณค่าหลักตามชนิด เช่น `count` นับแถวคำตอบ ส่วน `average` ใช้ค่าที่แปลงเป็นตัวเลขได้จากฟิลด์ที่เลือก หากไม่มีค่าตัวเลข ระบบคืน `null` สำหรับการรวมแบบตัวเลข [การรวมค่าตามประเภท](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/widget-data.ts#L19-L46)
3. ใช้ `Map` จัดกลุ่มตามวันเมื่อ Widget ไม่ได้เลือกฟิลด์ ถ้าเลือกฟิลด์ ระบบใช้รหัสตัวเลือกหรือค่าคำตอบที่มีเป็นคีย์ สมมติแถว A มี `opt-morning` และแถว B มี `opt-afternoon` ผลคือกลุ่มละ 1 ครั้ง การเปลี่ยนข้อความ «รอบเช้า» เป็น “Morning” ยังใช้รหัส `opt-morning` เดิม ถ้าคำถามเลือกได้หลายตัว หนึ่งแถวเพิ่มยอดได้หลายกลุ่ม กราฟใช้จำนวนของแต่ละกลุ่ม ส่วนการ์ดตัวเลขและเปรียบเทียบใช้ค่ารวม [การเลือกคีย์ของกลุ่ม](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/widget-data.ts#L83-L104) · [ข้อมูลที่เข้าแกนและชุดข้อมูลกราฟ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/builder/WidgetPreview.tsx#L170-L201) · [ค่าที่แสดงบนการ์ด](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/components/event/builder/WidgetPreview.tsx#L210-L233)
4. เมื่อเลือกเทียบช่วงก่อนหน้า ใช้ช่วงยาวเท่ากันซึ่งอยู่ก่อนช่วงปัจจุบัน หากช่วงนี้มี 2 รายการและช่วงก่อนมี 1 รายการ ค่าเปลี่ยนแปลงคือ `(2 − 1) ÷ 1 × 100 = 100%` ถ้าฐานเดิมเป็นศูนย์หรือไม่มีค่า ผลเปรียบเทียบคงเป็น `null` [วิธีคำนวณช่วงเปรียบเทียบ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/core/event/widget-data.ts#L106-L138)

`GET /api/event/analytics` ยังมีอยู่เป็น API อีกชุด บริการนั้นรับตัวกรองของตนเอง คืน `AnalyticsData` และรอเขียน audit ก่อนคืนผล ผู้อ่านที่ตามโค้ดหน้าจอ Dashboard ข้างต้นให้เริ่มที่ `/api/event/data` [Analytics API อีกชุด](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/api/event/analytics/route.ts#L7-L15) · [ตัวกรองของบริการ](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/analytics.ts#L88-L114) · [การรอ audit ก่อนคืนผล](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/services/event/analytics.ts#L353-L385)

อ่านต่อ [Submission Data](Submission-Data) · [Export](Export) · [Event Dashboard & Reporting](Event-Dashboard-and-Reporting)
