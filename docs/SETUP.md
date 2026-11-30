# คู่มือตั้งค่าก่อนใช้งานจริง

Production preview: `https://memberships.hr-phonixcenter.workers.dev`

Cloudflare resources ที่ผูกไว้แล้ว: Worker `memberships`, D1 `memberships-db`, R2 `memberships-assets`. ตั้งค่า allowlist เจ้าของร้านและ `SESSION_SECRET` เป็น Worker Secrets แล้ว ไม่ต้องคัดลอก secret เหล่านี้ไปใส่ GitHub. อีเมลผู้ดูแลไม่ถูกเก็บใน source code.

## 1) Cloudflare bindings

Worker `memberships` ใช้ bindings ดังนี้:
- D1 binding `DB` → `memberships-db`
- R2 binding `ASSETS` → `memberships-assets`

ไฟล์ `wrangler.jsonc` กำหนด IDs และชื่อทรัพยากรไว้แล้ว หากสร้างทรัพยากรใหม่ ให้แก้ database_id และ bucket_name ให้ตรงกัน

## 2) Worker variables และ secrets

ตั้งค่า `GOOGLE_CLIENT_ID` เป็น Worker Variable เพิ่มเติมก่อนใช้งาน ระบบ Google Sign-In จะยังไม่แสดงปุ่มให้เข้าสู่ระบบจนกว่าจะตั้งค่านี้

ตั้งค่าที่ Cloudflare Dashboard → Workers & Pages → memberships → Settings → Variables and Secrets

**Variables**
- `GOOGLE_CLIENT_ID`: Google OAuth Web Client ID
- `SMTP_HOST`: smtp.gmail.com
- `SMTP_PORT`: 465

**Secrets**
- `SESSION_SECRET`: สุ่มอย่างน้อย 32 ตัวอักษร (ตั้งไว้แล้วใน Cloudflare)
- `ADMIN_EMAILS`: อีเมล Google ที่อนุญาตเป็นแอดมิน คั่นด้วย comma (ตั้งไว้เป็น Cloudflare Secret แล้ว; อย่าใส่ใน GitHub)
- `THUNDER_API_KEY`: API key จาก Thunder Developer
- `THUNDER_PROMPTPAY_ID`: เบอร์มือถือ PromptPay ที่ลงทะเบียนไว้กับ Thunder และใช้กับฟิลด์ `msisdn`
- `SMTP_USER`: Gmail สำหรับส่งอีเมล
- `SMTP_APP_PASSWORD`: App Password ของ Gmail

ห้ามใส่ secret ใน GitHub source code, frontend, D1 settings หรือ screenshots และห้ามให้พนักงานทั่วไปเห็นค่าเต็ม

## 3) Google Sign-In

1. เปิด Google Cloud Console และสร้าง Project
2. ตั้ง OAuth consent screen ให้ตรงกับชื่อร้านและข้อมูลติดต่อ
3. สร้าง OAuth Client ID ประเภท Web application
4. เพิ่ม Authorized JavaScript origin เป็น URL ของ Worker เช่น `https://memberships.<workers-subdomain>.workers.dev`
5. นำ Client ID ไปใส่ใน Worker variable `GOOGLE_CLIENT_ID`
6. เพิ่ม Authorized JavaScript origin ให้ตรงกับ `https://memberships.hr-phonixcenter.workers.dev` (ห้ามใส่ path ต่อท้าย)
7. ตรวจสอบว่า Google account ที่จะใช้เข้าแอดมินตรงกับอีเมลใน Cloudflare Secret `ADMIN_EMAILS`
8. ทดสอบบัญชีที่ไม่ใช่แอดมินให้เข้าได้เฉพาะหน้าสมาชิก

ระบบใช้ Google ID token และตรวจลายเซ็นกับ Google JWKS ที่ฝั่ง Worker ก่อนสร้าง session cookie; อีเมลมาจาก Google และชื่อที่ลูกค้าแก้ไขได้จะไม่เปลี่ยน Google identity

## 4) Thunder

ระบบแบ่งการทำงานตาม API ของ Thunder:
- สร้าง PromptPay QR: API v1 `POST /qr/generate`
- ตรวจสลิปจากภาพ: API v2 `POST /verify/bank` โดยส่งภาพสลิปในช่อง `base64` พร้อม `matchAccount`, `matchAmount` และ `checkDuplicate` (ไฟล์สลิปไม่เกิน 4 MB)

ตั้ง `THUNDER_API_KEY` และ `THUNDER_PROMPTPAY_ID` ก่อนเปิดรับชำระเงินจริง ระบบจะตรวจยอด บัญชีผู้รับ และสลิปซ้ำ ถ้าบัญชีผู้รับ/ยอดไม่ตรง, สลิปซ้ำ หรือผลไม่ชัดเจน จะส่งเข้า manual review ไม่อนุมัติให้เอง

## 5) Gmail App Password

1. ใช้ Gmail สำหรับส่งแจ้งเตือนโดยเฉพาะ
2. เปิด 2-Step Verification
3. สร้าง App Password ตามเงื่อนไขของบัญชี Google
4. ตั้ง SMTP_USER และ SMTP_APP_PASSWORD ใน Worker Secrets
5. ตั้ง SMTP_HOST=smtp.gmail.com และ SMTP_PORT=465
6. ใช้เมนู Admin → Settings → ทดสอบอีเมล เพื่อทดสอบส่งจริง

ค่าเริ่มต้นคะแนนสะสมในฐานข้อมูล production คือ 1 คะแนนต่อยอดซื้อ 1 บาท และใช้ 100 คะแนนแลกส่วนลด 1 บาท; Owner สามารถเปลี่ยนได้ใน Admin → Settings

ระบบไม่ส่งรหัสผ่าน, App Password, OTP หรือ credential ที่เป็นความลับให้ลูกค้าทางอีเมล อีเมลใช้แจ้งสถานะและลิงก์คำสั่งซื้อเท่านั้น

## 6) R2 file storage

- รูปสินค้า: `public/products/` (อ่านได้ผ่าน endpoint สื่อสาธารณะ)
- สลิป: `private/slips/` (อ่านได้จากหลังบ้านและเจ้าของออเดอร์)
- ไฟล์ส่งมอบ: `private/deliveries/` (ต้อง login และเป็นเจ้าของออเดอร์)
- หลักฐาน Ticket/Claim: `private/support/`

Bucket ไม่ควรเปิด public access ทั้ง Bucket; Worker เป็นผู้ตรวจสิทธิ์ก่อนส่งไฟล์

## 7) ตั้งค่าแอดมินและสินค้า

หลังเข้าสู่ระบบด้วย Google account ที่อยู่ใน Cloudflare Secret `ADMIN_EMAILS` ให้เปิดเมนูเพิ่ม/แก้ไขสินค้าและแพ็กเกจได้จากหลังบ้าน; สร้าง/ปิดคูปอง, Flash Sale และระดับ VIP ได้จากเมนูที่เกี่ยวข้อง

1. Login ด้วย Google email ที่อยู่ใน ADMIN_EMAILS
2. ไป Admin → Products เพื่อเพิ่มสินค้า
3. เลือก category: app / game / font
4. เกมถูกบังคับให้เป็น manual fulfillment เสมอ
5. ฟอนต์และไฟล์ดิจิทัลสามารถตั้ง Auto Delivery เมื่อแนบไฟล์ใน R2
6. สินค้าแบบ stock code ต้องเติม stock ก่อน
7. ตั้งราคาสินค้า, warranty, ฟอร์มข้อมูลลูกค้า และเปิดขายเมื่อทดสอบแล้ว

## 8) กฎ Auto Delivery

Auto Delivery ใช้เฉพาะสินค้าดิจิทัลแบบไฟล์หรือรหัสที่มีในคลังและแอดมินเตรียมไว้เท่านั้น:
- ไม่ใช้กับ category `game`
- ไม่ยิง API เติมเกม
- ไม่สร้าง credential เอง
- ไม่ส่งข้อมูลลับผ่าน email
- จะแสดง Delivery ให้เจ้าของออเดอร์หลัง payment verified เท่านั้น

## 9) เงินคืนและเคลม

ระบบจัดการคำขอและสถานะเคลมในเว็บเท่านั้น การคืนเงินจริงต้องให้แอดมินโอนกลับตามช่องทางเดิมและบันทึกหลักฐาน จากนั้นจึงกดสถานะ Refunded ระบบไม่ทำธุรกรรมธนาคารแทนร้านค้า

## 10) Apply schema / local setup

ติดตั้ง dependency และรัน migration ได้ด้วย:

```bash
npm install
npx wrangler d1 migrations apply memberships-db --remote
npx wrangler dev
```

ระบบ production ที่สร้างไว้ได้ติดตั้ง schema ชุดเดียวกันแล้ว; migration ใช้ `IF NOT EXISTS` และ `INSERT OR IGNORE` เพื่อให้นำไปใช้ซ้ำได้อย่างปลอดภัย

## 11) GitHub Actions deployment

หากต้องการให้ push ไปยัง `main` deploy อัตโนมัติ ให้เพิ่ม Repository Secrets ใน GitHub:
- `CLOUDFLARE_API_TOKEN` (สิทธิ์ Workers Scripts: Edit และ D1: Edit ตามจำเป็น)
- `CLOUDFLARE_ACCOUNT_ID`

ห้ามใช้ Global API Key และห้าม commit token ลง repository

## 12) เปิดใช้งานจริง

ก่อนเปิดขาย ให้ทดสอบ:
- Google login / role
- QR ยอดถูกต้อง
- สลิปจริง / สลิปซ้ำ / ยอดไม่ตรง / บัญชีผู้รับผิด
- Email delivery และกรณีส่งไม่สำเร็จ
- Auto delivery ไฟล์และ stock code
- เกมค้างใน manual queue
- คูปอง, points ledger, VIP tier, Flash Sale quota และการยกเลิกออเดอร์
- ทดสอบ order risk hold และการปล่อยดำเนินการโดยแอดมิน
- Affiliate commission หลัง completed
- Ticket / claim / refund
- Backup และ log retention
