# createRichMenuAPI

LINE OA Chatbot + Rich Menu API — สร้าง Rich Menu ผ่าน API โดยไม่ง้อ Bot Designer พร้อมระบบ CMS จัดการ keyword / form / broadcast

> 🧪 **สถานะ: กำลังทดสอบ (testing)** — repo นี้เป็นตัวเทส เมื่อเสถียรแล้วจะย้ายไปตัว production

## โครงสร้างโปรเจกต์

```
createRichMenuAPI/
├── supabase/
│   └── functions/
│       └── line-webhook/
│           ├── index.ts           # Edge Function หลัก — LINE webhook, Form Builder, Gemini AI, Telegram alert
│           └── flex-messages.ts   # Flex Message templates (Welcome ฯลฯ)
├── cms/
│   └── index.html                 # หน้า Admin Dashboard / CMS (จัดการ keyword, form, broadcast)
├── database/
│   └── setup.sql                  # สร้าง 17 tables + RLS policies (รันใน Supabase SQL Editor)
├── .env.example                   # รายการ environment variables ที่ต้องตั้ง
└── .gitignore
```

## ส่วนประกอบหลัก

### 1. Edge Function (`supabase/functions/line-webhook/`)
Deno runtime บน Supabase Edge Functions ทำหน้าที่:
- รับ LINE webhook events
- Dynamic Form Builder (ถาม-ตอบทีละ field พร้อมปุ่มย้อนกลับ/ยกเลิก)
- Gemini AI ตอบอัตโนมัติ
- แจ้งเตือนแอดมินผ่าน Telegram (รองรับรูป)
- จัดการ Rich Menu + Storage buckets

### 2. CMS Dashboard (`cms/index.html`)
หน้าเว็บจัดการหลังบ้าน (Tailwind + Supabase JS client):
- จัดการ keyword / reply
- Form Builder
- Broadcast / Narrowcast
- จัดการ user profile + VIP

### 3. Database (`database/setup.sql`)
17 tables ครอบคลุม: rich_menus, keywords, user_profiles, chat_history, forms, form_fields, form_submissions, broadcast_history, tags, audiences ฯลฯ + RLS policies

## วิธีติดตั้ง

### Database
1. เปิด Supabase → SQL Editor
2. รัน `database/setup.sql` (จะ drop ตารางเดิมแล้วสร้างใหม่ทั้งหมด — ระวังข้อมูลเดิมหาย)

### Edge Function
```bash
# ตั้ง env vars ใน Supabase ก่อน (ดู .env.example)
supabase functions deploy line-webhook
```

### CMS
1. คัดลอก `cms/index.html` ไป host (Cloudflare Pages / Netlify)
2. แก้ค่า `LIFF_ID`, `SUPABASE_URL`, `SUPABASE_KEY` ในไฟล์ (บรรทัด ~290)

## Environment Variables
ดู `.env.example` — ต้องตั้งใน Supabase Edge Function settings:
`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `LINE_CHANNEL_ACCESS_TOKEN`, `GEMINI_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`

## ⚠️ หมายเหตุด้านความปลอดภัย (technical debt)
- `cms/index.html` ใช้ `SUPABASE_KEY` (anon key) ฝั่ง frontend — ต้องพึ่ง RLS คุมให้แน่นก่อน launch จริง
- `setup.sql` เปิด RLS policy ให้ `anon` ทำได้ทุกอย่าง (ALL) — เหมาะกับ dev/test แต่ต้องรัดกุมขึ้นก่อน production
