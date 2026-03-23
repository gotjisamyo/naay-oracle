# Retrospective — 2026-03-23 Full Session

## สิ่งที่ทำ

### MeowChat
- **meowchat-landing:** Demo 6 ธุรกิจ × 4 personality, FAQ, DPA page, Pricing update
- **meowchat-engine:** สร้างใหม่ TypeScript+Hono+Gemini (ย้ายจาก Anthropic)
- **meowchat-admin-dashboard:** sidebar icon fix, real API connection, ราคาแสดงผลถูกต้อง
- **meowchat-merchant-dashboard:** สร้างใหม่ 21 files, push GitHub ครบ

### Oracle Systems
- **mawsom-oracle:** Oracle Framework integrated + briefed Hindsight bank:mawsom
- **naay-oracle:** สร้างวันนี้ (นี่แหละ) — soul, brain, philosophy, ψ/, CLAUDE.md
- **Hindsight bank:นาย + bank:mawsom:** briefed ครบ

## Key Learnings

- `git config user.email` / `user.name` ต้องตั้งก่อน commit เสมอในระบบนี้
- Hindsight API ใช้ field `"items"` ไม่ใช่ `"memories"` (ผิดอยู่ครั้งนึง)
- meowchat-store คือ repo ที่สร้างผิด — production repo คือ meowchat-landing
- spawn sub-agents parallel ได้ดีมากสำหรับ independent tasks
- dangerouslyDisableSandbox=true ต้องใช้ทุก Bash call ในระบบนี้

## Pending (ยังไม่เสร็จ)
- LINE webhook `/api/line/webhook` → 404
- Stripe price_id ยังไม่ผูก
- meowchat-engine deploy ยังไม่ทำ
- my.meowchat.store Vercel setup

## Patterns ที่เจอ
- งานสร้าง project ใหม่ → ทำ git init + config user ก่อนเสมอ
- API integration → เช็ค field names จาก actual response ก่อน assume

## Forward
- ทำ ψ/ retrospective ทุก session สำคัญ
- Hindsight store หลังงานใหญ่เสร็จ
- บันทึก learnings ทุก pattern ที่ซ้ำมากกว่า 2 ครั้ง
