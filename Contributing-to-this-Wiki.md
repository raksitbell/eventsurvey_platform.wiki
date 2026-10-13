# Contributing to this Wiki

## แหล่งความจริง (source of truth)

Wiki นี้สรุปมาจากเอกสารในรีโป:

| หน้า Wiki | มาจาก |
|---|---|
| [Product Overview](Product-Overview), [Roadmap and Status](Roadmap-and-Status), [Getting Started](Getting-Started) | `README.md` |
| [Project Structure](Project-Structure), [BFF and Data Binding](BFF-and-Data-Binding), [Coding Conventions](Coding-Conventions), [Internationalization](Internationalization), [Styling Guide](Styling-Guide), [Component Guidelines](Component-Guidelines), [Dos and Don'ts](Dos-and-Donts) | `AGENTS.md` |
| [Roles and Permissions](Roles-and-Permissions) | `README.md` + `AGENTS.md` |

**เวลากฎเปลี่ยน ให้แก้ที่ `AGENTS.md` / `README.md` ก่อน** แล้วอัปเดต Wiki ตาม — เพราะ AI agents และ code review อ่านจากไฟล์ในรีโป ไม่ได้อ่าน Wiki

## แก้ผ่าน web

กดปุ่ม **Edit** ที่มุมขวาบนของแต่ละหน้า

## แก้ผ่าน git (แนะนำเมื่อแก้หลายหน้า)

```bash
git clone https://github.com/raksitbell/eventsurvey_platform.wiki.git
cd eventsurvey_platform.wiki
# แก้ไฟล์ .md
git add -A && git commit -m "docs(wiki): ..." && git push
```

## กฎการเขียน

- ชื่อไฟล์ = ชื่อหน้า; ใช้ `-` แทนช่องว่าง (`Getting-Started.md` → หน้า `Getting Started`)
- ลิงก์ภายในใช้ชื่อหน้าเปล่า: `[Getting Started](Getting-Started)`
- `_Sidebar.md` และ `_Footer.md` แสดงทุกหน้า — เพิ่มหน้าใหม่แล้วอย่าลืมเพิ่มใน `_Sidebar.md` และสารบัญใน [Home](Home)
- ภาษา: ไทยเป็นหลัก ศัพท์เทคนิคคงภาษาอังกฤษ (ให้ตรงกับสไตล์ `README.md` / `AGENTS.md`)
