# memberships

ระบบร้านค้าสินค้าดิจิทัลและสมาชิกสำหรับ Cloudflare Workers

- Storefront สำหรับแอปพรีเมียม เกม และฟอนต์
- Google Sign-In เท่านั้น (ไม่มีระบบรหัสผ่าน)
- Member / VIP / คะแนน / คูปอง / Flash Sale
- Affiliate share links / Commission / Withdrawal
- Editable VIP tiers, member administration and points ledger
- Order workflow, payment slip verification (Thunder), claims/refunds, tickets และ activity log
- Auto Delivery สำหรับไฟล์และโค้ดสินค้าดิจิทัลที่เตรียมไว้เท่านั้น
- เกมเติมโดยแอดมินเท่านั้น ไม่มีการเรียก API เติมเกมอัตโนมัติ
- Cloudflare D1 เก็บข้อมูล, R2 เก็บไฟล์, Worker ชื่อ `memberships`

## Live Worker endpoint

- Preview URL: https://memberships.hr-phonixcenter.workers.dev
- Health endpoint: https://memberships.hr-phonixcenter.workers.dev/health

## Cloudflare resources

| Resource | Name |
|---|---|
| Worker | `memberships` |
| D1 | `memberships-db` |
| R2 | `memberships-assets` |

## สถานะการตั้งค่าปัจจุบัน

ทรัพยากร Cloudflare และ Worker ถูกสร้าง/ผูกไว้แล้ว และมี Owner allowlist สำหรับ Google account ที่กำหนดไว้ใน Worker Settings แล้ว แต่ยังต้องใส่ Google OAuth Client ID, Thunder API key/PromptPay ID และ Gmail sender/App Password ก่อนเปิดเข้าสู่ระบบ รับเงิน และส่งอีเมลจริง

## หมายเหตุเรื่องความเป็นส่วนตัวของ Source Code

Repository นี้ปัจจุบันเป็น Public หากไม่ต้องการให้บุคคลทั่วไปดู source code ให้เปลี่ยน Repository visibility เป็น Private ใน GitHub → Settings → General → Danger Zone → Change repository visibility

## Setup ก่อนเปิดขายจริง

1. ตั้งค่า Worker secrets/vars ตาม `docs/SETUP.md`
2. ตั้ง Google OAuth Web Client ID และเพิ่ม Worker URL เป็น Authorized JavaScript origin
3. ตั้ง Thunder API key + PromptPay ID
4. ตั้งเฉพาะ Secret `SMTP_APP_PASSWORD`; ระบบใช้อีเมลรายการแรกใน `ADMIN_EMAILS` เป็นผู้ส่ง
5. ตรวจสอบ Cloudflare Secret `ADMIN_EMAILS` ให้ตรงกับ Google email ของเจ้าของร้าน (ตั้งไว้แล้วใน Worker; ไม่ต้องใส่ใน source code)
6. เพิ่มสินค้าและราคาในหน้า Admin แล้วเปิดขาย
7. ทดสอบชำระเงิน, ตรวจสลิป, อีเมล, ดาวน์โหลด และการคืนเงินด้วยรายการทดสอบก่อนเปิดร้าน
8. หากต้องการ auto deploy จาก GitHub ให้ตั้ง Repository Secrets ตาม `docs/SETUP.md`

## Apply D1 migrations (กรณีสร้างสภาพแวดล้อมใหม่)

```bash
npx wrangler d1 migrations apply memberships-db --remote
```

ฐานข้อมูล production ที่สร้างไว้สำหรับโปรเจกต์นี้ได้รัน schema เริ่มต้นแล้ว คำสั่งนี้ใช้สำหรับสภาพแวดล้อมใหม่หรือการติดตั้งซ้ำ

## Development

```bash
npm install
npx wrangler dev
```

ใช้ `.dev.vars.example` เป็นรายการตัวแปรสำหรับ local development และเพิ่มค่าจริงในไฟล์ `.dev.vars` (ห้าม commit ไฟล์นี้)

## Deploy

GitHub Actions deploy เมื่อ push ไปยัง `main` โดยต้องตั้ง GitHub Actions secrets:
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

หรือ deploy จากเครื่อง:

```bash
npx wrangler deploy
```

> การสร้าง QR และตรวจสลิปต้องใช้ข้อมูลบัญชี Thunder ของร้านจริง ระบบจะไม่สร้าง QR ปลอมและจะไม่ถือว่ารูปสลิปที่อัปโหลดคือการชำระเงินสำเร็จ
