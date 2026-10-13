# EventSurvey Platform Wiki

Frontend ของ **Event + Survey Management Platform** (SRS v1.0.0)
แอปสำหรับสร้างและบริหารอีเวนต์ การลงทะเบียน และการตอบแบบสอบถาม พร้อม Dashboard สรุปผลและส่งออกรายงาน

- **SRS:** [Software Requirement Specification (Draft)](https://docs.google.com/document/d/1iNZTqeIchjKrGc6Cm_lpYVGl5y6Mp--KHQrXXUgzPa0/edit)
- **Mock API:** https://eventmockapi.vercel.app
- **Stack:** Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · next-intl v4

## เริ่มที่นี่

| ถ้าคุณคือ… | อ่านหน้านี้ |
|---|---|
| คนใหม่ในทีม | [Getting Started](Getting-Started) → [Project Structure](Project-Structure) |
| คนที่จะเขียนฟีเจอร์ | [Coding Conventions](Coding-Conventions) · [Component Guidelines](Component-Guidelines) · [Dos and Don'ts](Dos-and-Donts) |
| คนที่ดูภาพรวมสินค้า | [Product Overview](Product-Overview) · [Roles and Permissions](Roles-and-Permissions) |
| คนที่ต่อข้อมูล / API | [BFF and Data Binding](BFF-and-Data-Binding) · [Backend Mock API](Backend-Mock-API) |
| คนที่ทำ UI / ธีม | [Styling Guide](Styling-Guide) · [Internationalization](Internationalization) |
| คนที่อยากรู้ว่าเหลืออะไร | [Roadmap and Status](Roadmap-and-Status) |

## สารบัญทั้งหมด

### Product
- **[Product Overview](Product-Overview)** — วัตถุประสงค์, ขอบเขต, Business Rules (BR-001 – BR-009)
- **[Roles and Permissions](Roles-and-Permissions)** — IAM RBAC, path access, impersonation
- **[Roadmap and Status](Roadmap-and-Status)** — สิ่งที่มีแล้ว / ยังไม่มี ตาม Must Have ของ SRS

### Development
- **[Getting Started](Getting-Started)** — prerequisites, env, scripts, demo accounts
- **[Project Structure](Project-Structure)** — repo map และหน้าที่ของแต่ละโฟลเดอร์
- **[BFF and Data Binding](BFF-and-Data-Binding)** — route handlers, services, การ join ข้อมูล
- **[Backend Mock API](Backend-Mock-API)** — resources และเอกสารฝั่ง backend

### Standards
- **[Coding Conventions](Coding-Conventions)** — ที่วางไฟล์, naming, server/client components
- **[Internationalization](Internationalization)** — กฎ next-intl, navigation, translation keys
- **[Styling Guide](Styling-Guide)** — Tailwind v4 theme tokens, dark mode, logical properties
- **[Component Guidelines](Component-Guidelines)** — โครงสร้าง component, charts, icons, modals
- **[Dos and Don'ts](Dos-and-Donts)** — ข้อห้ามและกับดักที่เจอจริงในโปรเจกต์นี้

---

> Wiki นี้สรุปจากเอกสารอ้างอิงในรีโป: `README.md` และ `AGENTS.md`
> แก้ที่รีโปแล้วอัปเดต Wiki ให้ตรงกันด้วย — ดู [Contributing to this Wiki](Contributing-to-this-Wiki)
