# Project Structure

> ที่มา: `AGENTS.md` (Repo Map), `README.md`

> Route groups `(name)/` เป็นโฟลเดอร์เชิงจัดระเบียบของ Next.js App Router — **ไม่มีผลกับ URL path**
> แผนที่นี้หยุดที่ระดับที่พอให้เห็นภาพ ไม่ได้ไล่ทุกไฟล์ — ให้เปิดดู subfolder จริงประกอบ

```
src/
├── app/                         # routes (Next.js App Router)
│   ├── [locale]/                # localized routes (next-intl)
│   │   ├── (auth)/              # full-width auth shell (ไม่มี sidebar)
│   │   │   └── login/           # /login
│   │   ├── (admin)/             # dashboard shell (sidebar + header)
│   │   │   └── admin/           # /admin, /admin/users
│   │   ├── (event)/             # dashboard shell (sidebar + header)
│   │   │   └── event/           # /event
│   │   ├── (error)/error/       # TailAdmin-style 403/404/500/503 pages
│   │   ├── page.tsx             # / → redirect ตาม auth role
│   │   └── layout.tsx, not-found.tsx
│   ├── api/                     # Next.js BFF route handlers เท่านั้น
│   │   ├── auth/login/route.ts
│   │   ├── admin/               # users, users/[id], overview
│   │   └── event/workspace/     # current event ของ owner/sub_user
│   └── favicon.ico, globals.css
├── components/
│   ├── admin/                   # PlatformOverview, UsersTable, charts
│   ├── auth/                    # LoginForm, AuthGuard, ImpersonationBanner
│   ├── event/                   # UI ของพื้นที่อีเวนต์
│   ├── ui/                      # primitives: button, dropdown…
│   ├── form/                    # Label + input/
│   ├── common/                  # LanguageSwitcher, ThemeToggle, breadcrumb…
│   └── header/                  # UserDropdown
├── core/                        # shared non-UI helpers
│   ├── api/                     # app client (/api) + mock client (server)
│   └── auth/                    # session, permissions, client auth helpers
├── services/                    # data binding แยกตาม area (peer ของ types/)
│   ├── admin/                   # users.ts, overview.ts
│   ├── auth/                    # login.ts
│   └── event/                   # workspace.ts
├── types/                       # shared types แยกตาม area (peer ของ services/)
│   ├── admin/                   # users.ts, overview.ts
│   ├── event/                   # workspace.ts
│   └── auth.ts, user.ts, mock.ts
├── i18n/                        # routing.ts, request.ts, navigation.ts, languages.ts
├── messages/                    # th.json, en.json
├── layout/                      # AppSidebar, AppHeader, Backdrop
├── context/                     # AuthContext, SidebarContext, ThemeContext
├── hooks/                       # useModal, useGoBack, useClickOutside
├── icons/                       # .svg + index.tsx barrel (SVGR)
├── lib/                         # thin re-exports (ควรใช้ @/core, @/types/user แทน)
├── proxy.ts                     # next-intl routing middleware
└── utils/
```

## หลักการวางของ

| ของที่จะเพิ่ม | ที่ถูกต้อง |
|---|---|
| Page ใหม่ | ใน route group ที่ตรงกัน ภายใต้ `[locale]` เสมอ |
| Domain logic / types | `src/core/<domain>/` และ `src/types/` (ห้ามมี UI ใน `core/`) |
| Data binding | `src/services/<area>/*.ts` เท่านั้น |
| Component ที่ใช้ซ้ำ | `components/<feature>/` ถ้าเจาะจง domain, ไม่งั้น `components/common/` หรือ `components/ui/` |
| Icon | วาง `.svg` ใน `icons/` แล้ว export จาก `index.tsx` barrel |

## Import conventions

- Path alias `@/*` → `src/*`
- ควรใช้ `@/core/*`, `@/services/<area>/…`, `@/types/<area>/…`, `@/components/*`
- **import ไฟล์จริงตรง ๆ** — ไม่มี barrel `index.ts` re-export สำหรับ `services/` และ `types/`
- relative import ใช้ได้ภายใน feature folder เดียวกัน

ดูต่อ: [Coding Conventions](Coding-Conventions)
