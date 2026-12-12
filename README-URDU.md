# AL NAFEES MANPOWER CONSULTANT — Website Starter

یہ Next.js + Supabase پر مبنی ابتدائی full-stack project ہے۔ اس میں public website pages، Supabase database سے jobs دکھانا، admin login، job draft بنانا اور publish/unpublish کرنا شامل ہے۔

## 1) ضروری چیزیں
- Windows 10/11
- Node.js LTS (https://nodejs.org)
- VS Code (https://code.visualstudio.com)
- Supabase account (https://supabase.com)

## 2) Project کھولیں
1. ZIP extract کریں۔
2. VS Code کھولیں۔
3. File > Open Folder سے `al-nafees-website` folder کھولیں۔
4. VS Code میں Terminal > New Terminal کھولیں۔

## 3) Dependencies install کریں
Terminal میں:
```bash
npm install
```

## 4) Supabase database بنائیں
1. Supabase پر نیا project بنائیں۔
2. Project کے اندر SQL Editor کھولیں۔
3. `supabase/schema.sql` فائل کھول کر پورا SQL copy کریں۔
4. SQL Editor میں paste کریں اور Run دبائیں۔
5. Project Settings > API سے Project URL اور anon/public key copy کریں۔

## 5) Environment file بنائیں
Project کے root folder میں `.env.local` نام کی نئی فائل بنائیں۔ اس میں:
```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```
`YOUR...` کی جگہ اپنی Supabase values لگائیں۔ Service role key کبھی browser/client code میں نہ ڈالیں۔

## 6) Admin account بنائیں
1. Supabase Dashboard > Authentication > Users کھولیں۔
2. Add User پر click کریں۔
3. اپنا office email اور ایک مضبوط password دیں۔
4. Email confirm کریں۔
5. Website میں `/admin/login` کھول کر اسی email/password سے login کریں۔

اہم: اس starter میں ہر authenticated Supabase user کو admin-level database policies دی گئی ہیں۔ Production میں staff roles بنانے اور محدود کرنے سے پہلے صرف trusted account بنائیں۔ Public sign-ups بند رکھیں۔

## 7) Logo لگائیں
آپ کا اصل logo `public/logo.webp` کے نام سے رکھا گیا ہے۔ اسے تبدیل نہ کریں۔ اگر آپ logo update کرنا چاہیں تو اسی نام سے نئی approved image رکھیں۔

## 8) Website چلائیں
Terminal:
```bash
npm run dev
```
Browser میں `http://localhost:3000` کھولیں۔
- Public website: `http://localhost:3000`
- Current jobs: `/jobs`
- Admin login: `/admin/login`
- Admin dashboard: `/admin`

## 9) Production سے پہلے لازمی کام
یہ starter ابھی مکمل production CMS نہیں ہے۔ اصل امیدواروں کے CNIC، پاسپورٹ یا CV جمع کرنے سے پہلے یہ کام مکمل اور test کریں:
- Secure private Supabase Storage buckets اور signed download URLs
- Candidate document upload + file type/size checks
- Admin role table اور granular role-based policies (Super Admin / Staff)
- Password reset flow اور optional MFA
- Admin activity logs
- Applications admin list, status editor, private notes, secure document viewer/export
- Website pages, company settings, banners, gallery, testimonials, news and category management
- Application reference number and admin notifications
- Spam protection / rate limiting / CAPTCHA
- Privacy policy and terms reviewed for actual business and applicable law
- Backups, monitoring, domain, HTTPS and deployment testing

اس لیے ابھی public users کو حساس documents upload کرنے کے لیے نہ کہیں۔ موجودہ application form صرف بنیادی text details جمع کرتا ہے۔
