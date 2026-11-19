# Event Dashboard & Reporting Architecture

เอกสารนี้อธิบายสถาปัตยกรรม โครงสร้างคอมโพเนนต์ และแนวทางการทำงานของระบบ **Event Dashboard Builder & Reporting** ในฝั่ง Frontend (`src/components/event/`, `src/services/event/`, `src/core/event/`) เพื่อให้ทีมเข้าใจภาพรวมได้ง่าย

หากต้องการตามรอยข้อมูลตั้งแต่ตัวกรองถึงกราฟ ให้เริ่มที่ [Analytics](Analytics) สำหรับที่มาของคำตอบและการคำนวณความครบถ้วน ดู [Submission Data](Submission-Data) ส่วนวิธีสร้าง CSV และพิมพ์รายงานอยู่ใน [Export](Export)

---

## 1. ภาพรวมระบบ (Overview)

แดชบอร์ดและหน้ารายงานอยู่ใน Event Workspace เส้นทางหลักใน `dev` ที่ commit `b0e0296` มีดังนี้

| หน้า (Route) | โฟลเดอร์หลัก | หน้าที่หลัก |
|---|---|---|
| `/event` | `src/components/event/workspace/` | แสดงข้อมูล Event ปัจจุบัน สถานะ และบทบาทของผู้ใช้ |
| `/event/analytics` | `src/app/[locale]/(event)/event/analytics/` | ส่งต่อไปยัง `/event/dashboard` |
| `/event/dashboard`<br/>`/event/dashboard/builder` | `src/components/event/builder/` | แดชบอร์ดหลักของกิจกรรมและหน้า **3×3 Interactive Builder** |
| `/event/responses`<br/>`/event/exports`<br/>`/event/trash` | `src/components/event/reports/` | ตารางข้อมูลคำตอบ, ส่งออกรายงาน CSV/PDF และกู้คืนรายการที่ถูกลบภายใน 30 วัน |

[Analytics redirect](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28event%29/event/analytics/page.tsx#L1-L6) · [Dashboard](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28event%29/event/dashboard/page.tsx#L1-L4) · [Dashboard Builder](https://github.com/raksitbell/eventsurvey_platform/blob/b0e029640e4821fd742713c83f4f948ff01253df/src/app/%5Blocale%5D/%28event%29/event/dashboard/builder/page.tsx#L1-L4)

---

## 2. โครงสร้างโฟลเดอร์ (Folder Hierarchy)

โครงสร้างใน `src/components/event/` แยกตาม Domain และยึดหลัก **Single Responsibility** (แยก Container, Custom Hook และ Presentational Components ออกจากกัน):

```text
src/components/event/
├── workspace/                        # หน้า Event Workspace (/event)
│   └── EventWorkspacePanel.tsx       # แสดงข้อมูลอีเวนต์ปัจจุบัน สถานะ และสิทธิ์ของผู้ใช้
│
├── builder/                          # Event Dashboard และ 3×3 Builder (/event/dashboard)
│   ├── PublishedDashboard.tsx        # Container หลัก: จัดการ State, Save/Load Draft, Publish API
│   ├── DashboardBuilder.tsx          # Entry alias สำหรับ /event/dashboard/builder
│   ├── useDashboardPointerDrag.ts    # Custom Hook: คำนวณพิกัด 2D Drag & Drop (60–120fps) + Focus Scroll
│   ├── DashboardToolbar.tsx          # แถบเครื่องมือด้านบน + ปุ่มลาก/คลิกเพิ่มวิดเจ็ตใหม่
│   ├── DashboardDragGhost.tsx        # การ์ดลอย (Floating Ghost Card) ที่เคลื่อนที่ตามเมาส์ขณะลาก
│   ├── DashboardWidgetCard.tsx       # การ์ดแต่ละใบบนกริด 3×3 + Spotlight Focus + Drawer ตั้งค่าที่เกาะกับการ์ด + Footer
│   ├── WidgetPreview.tsx             # แสดงเนื้อหาภายในของการ์ด (Header, Source Link Badge, Date Badge, ตัวเลข/กราฟ)
│   ├── WidgetSettings.tsx            # ฟอร์มตั้งค่าวิดเจ็ต (Alignment 3 ทิศทาง, ฟอร์ม/ฟิลด์, ประเภทกราฟ, ช่วงวันที่อีเวนต์)
│   ├── WidgetSizeMenu.tsx            # Drawer ปรับขนาดการ์ด (เลื่อนจากล่างขึ้นบน: Small, Medium, Large, Custom 3×3)
│   └── HoldToDeleteButton.tsx        # ปุ่มกดค้างเพื่อลบวิดเจ็ตพร้อมแถบสถานะสีแดง
│
└── reports/                          # ระบบรายงาน (/event/responses, /event/exports, /event/trash)
    ├── ReportShell.tsx               # โครงสร้างหลักและแถบแท็บนำทาง (Dashboard, Responses, Exports, Trash)
    ├── ResponsesView.tsx             # ตารางข้อมูลคำตอบ + ตัวกรองตามแบบฟอร์ม (?formId=...)
    ├── ExportsView.tsx               # หน้าส่งออกไฟล์ CSV และพิมพ์รายงาน PDF
    └── TrashView.tsx                 # หน้ากู้คืนแบบฟอร์มที่ถูกลบภายใน 30 วัน
```

---

## 3. ลำดับชั้นของคอมโพเนนต์ (Component Hierarchy)

แผนภาพแสดงความสัมพันธ์และการไหลของข้อมูลในระบบ **Event Dashboard Builder** (`src/components/event/builder/`):

```mermaid
flowchart TD
    PD["PublishedDashboard.tsx<br/>(Container: State, Drafts, Publish API)"]
    HOOK["useDashboardPointerDrag.ts<br/>(2D Pointer Drag Engine + Drawer Focus Scroll)"]
    TB["DashboardToolbar.tsx<br/>(Header, Mode Toggle, +Widget Palette)"]
    GHOST["DashboardDragGhost.tsx<br/>(Floating Drag Card)"]
    CARD["DashboardWidgetCard.tsx<br/>(3×3 Grid Card Shell + Spotlight Focus)"]
    SETTINGS["WidgetSettings.tsx<br/>(Side/Top Attached Drawer Form)"]
    PREVIEW["WidgetPreview.tsx<br/>(Title, Source Link, Date Badge, Chart/KPI)"]
    DEL["HoldToDeleteButton.tsx<br/>(Bottom-Left Hold-to-Delete)"]
    SIZE["WidgetSizeMenu.tsx<br/>(Bottom-to-Top Size Drawer: Small / Medium / Large / Custom 3×3)"]

    PD --> HOOK
    PD --> TB
    PD --> GHOST
    PD --> CARD
    CARD --> SETTINGS
    CARD --> PREVIEW
    CARD --> DEL
    CARD --> SIZE
```

---

## 4. ฟีเจอร์หลักและการออกแบบ UX (Key Features & UX Design)

### 4.1 กริด 3×3 และการปรับขนาดการ์ดแบบ Drawer ล่างขึ้นบน (`WidgetSizeMenu`)
- พื้นที่แดชบอร์ดใช้ระบบ **3 คอลัมน์ × 3 แถว** (`grid_span: 1 | 2 | 3`, `row_span: 1 | 2 | 3`) พร้อม `grid-flow-row-dense` เพื่อจัดเรียงการ์ดให้เต็มพื้นที่อัตโนมัติ
- ปุ่มปรับขนาดการ์ดอยู่ที่มุมขวาล่างของการ์ด เมื่อคลิกจะเลื่อน **Drawer จากล่างขึ้นบน** แสดงตัวเลือกพร้อมไอคอนที่ไล่ขนาดจากเล็กไปใหญ่:
  - **Small / เล็ก (`1×1`)** — กว้าง 1 คอลัมน์ × สูง 1 แถว
  - **Medium / กลาง (`2×2`)** — กว้าง 2 คอลัมน์ × สูง 2 แถว
  - **Large / ใหญ่ (`3×3`)** — กว้าง 3 คอลัมน์ × สูง 3 แถว
  - **Custom / ปรับแต่งเอง (`3×3` Matrix)** — กางตาราง 9 ช่องให้เลือกขนาดความกว้าง × ความสูงได้อิสระ (เช่น `2×1`, `3×1`, `1×2`, `2×3`)

### 4.2 การลากวาง 2 มิติแบบอิสระ (`useDashboardPointerDrag` + `DashboardDragGhost`)
- ใช้ `PointerEvent` ร่วมกับการแคชพิกัดการ์ด (`getBoundingClientRect`) ตอนเริ่มลาก และอัปเดตตำแหน่งการ์ดลอยผ่าน `transform: translate3d(...)` บน DOM โดยตรง
- ไม่เกิดการ Re-render ของ React ในทุกเฟรมที่ขยับเมาส์ ทำให้ลากการ์ดได้ลื่นไหลและสลับตำแหน่งกับช่องเป้าหมายบนกริด 3×3 ได้ทันที

### 4.3 Spotlight Focus & แผงตั้งค่าที่เกาะติดกับการ์ด (`DashboardWidgetCard` + `WidgetSettings`)
- เมื่อกดปุ่มแก้ไขบนการ์ด (`PencilSquareIcon` ที่เลื่อนเปิดเป็นปุ่ม *"ตั้งค่า / Configure"*):
  - พื้นหลังทั้งหมดจะถูกดิมและเบลอ (`Backdrop Blur`) เพื่อโฟกัสเฉพาะการ์ดที่กำลังแก้ไขและแผงตั้งค่า
  - **การเปิดแผงตั้งค่าตามขนาดการ์ด**:
    - การ์ดขนาด **Small (`1` คอลัมน์)** และ **Medium (`2` คอลัมน์)**: เปิดแผงตั้งค่าออกทาง **ด้านข้าง** ของการ์ด (ขวา หรือซ้ายหากชิดขอบจอขวา)
    - การ์ดขนาด **Large (`3` คอลัมน์)**: เปิดแผงตั้งค่าออกทาง **ด้านบน** ของการ์ด พร้อมเลื่อนหน้าจอ (Smooth Scroll Focus) ให้กล่องตั้งค่าอยู่ชิดใต้แถบ Sticky Header พอดี

### 4.4 การจัดตำแหน่งเนื้อหา ช่วงเวลาอีเวนต์ และลิงก์แหล่งข้อมูล (`WidgetPreview` + `WidgetSettings`)
- **Content Alignment 3 ทิศทาง (`left`, `center`, `right`)**: ปรับตำแหน่งเฉพาะเนื้อหาตัวเลข/กราฟภายในของการ์ด โดยไม่กระทบหัวข้อการ์ดและ Legend
- **ช่วงเวลาตามระยะเวลาจัดงานอีเวนต์ (`date_from` – `date_to`)**: อ้างอิงวันเริ่มต้น (`starts_at`) และวันสิ้นสุด (`ends_at`) ของ Event เป็นค่าเริ่มต้น พร้อมปุ่มลัด *ตามช่วงเวลาอีเวนต์*, *7 วัน*, *30 วัน*, *90 วัน*
- **ลิงก์ไปยังข้อมูลคำตอบต้นทาง**: Badge แหล่งข้อมูลบนการ์ดสามารถคลิกเพื่อเปิดดูรายการคำตอบของแบบฟอร์มนั้นที่หน้า `/event/responses?formId=...` ได้ทันที

### 4.5 ปุ่มกดค้างเพื่อลบ (`HoldToDeleteButton`)
- ปุ่มลบวิดเจ็ตมุมซ้ายล่างของการ์ดใช้รูปแบบ **กดค้างเพื่อลบ (Hold-to-Delete ~0.95 วินาที)** พร้อมแถบสีแดงวิ่งตามความคืบหน้า ช่วยป้องกันการเผลอกดลบโดยไม่ต้องเปิด Modal ยืนยันซ้ำซ้อน

---

## 5. ระบบไอคอน (Heroicons Standardization)

โปรเจกต์ใช้แพ็กเกจ `@heroicons/react/24/outline` โดย re-export ผ่าน [`src/icons/index.tsx`](https://github.com/raksitbell/eventsurvey_platform/blob/dev/src/icons/index.tsx) ด้วยชื่อตรงของ Heroicons (ไม่ใช้ `export ... as ...`) เพื่อให้ค้นหาและบำรุงรักษาได้ง่าย:

- **ประเภทกราฟและวิดเจ็ต**: `ChartBarIcon`, `ChartPieIcon`, `PresentationChartLineIcon`, `SparklesIcon`, `BoltIcon`, `TableCellsIcon`
- **การจัดตำแหน่งเนื้อหา**: `Bars3BottomLeftIcon`, `Bars3Icon`, `Bars3BottomRightIcon`
- **ขนาดการ์ดและกริด**: `StopIcon` (ไล่ขนาด `size-3.5` / `size-4.5` / `size-5.5`), `SquaresPlusIcon`, `Squares2X2Icon`
- **การควบคุมและการนำทาง**: `HandRaisedIcon`, `PencilSquareIcon`, `TrashIcon`, `CircleStackIcon`, `CalendarDaysIcon`, `ChevronUpIcon`, `ChevronLeftIcon`, `ChevronDownIcon`, `ArrowRightIcon`
