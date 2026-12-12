# PROJECT-STATUS.md — دانش‌یار پرو

**تاریخ snapshot**: ۱۴۰۵/۱۲/۱۲ (۲۰۲۶-۱۲-۱۲)

## وضعیت Git
- **local main**: 5 commit
- **remote main (origin)**: 30 commit (30 commits ahead)
- ** divergence**: 0 behind, 30 ahead (local is behind remote by 30 commits)
- **Last local commit**: `a7c0d8d feat(auth): complete authentication system`
- **Last remote commit**: not fetched recently (30 ahead)

## انجام‌شده (فقط قابل تأیید از کد/کامیت)
- سیستم احراز هویت کامل با Google OAuth (کامیت `a7c0d8d`)
- لیست سیاه ایمیل موقت با ۱۰۰+ دامنه (فایل `tempEmailBlacklist.ts`)
- ۷ تست جدید، همه پاس (vitest run)
- Graphify v0.9.97 ইনستال و اتوماسیون CI (`graphify-update.yml`)
- MASTER-PLAN.md به‌روز با ۵ دستگاه + ۱۰ لایه دفاعی
- .git/info/exclude به‌روز شده (zcode/, mcp-results/)
- tempEmailBlacklist.test.ts_unit tests پاس

## نیمه‌کاره / تأییدنشده
- **MCP Supabase**: اتصال namofeq (تست اجرا نشد، token خالی override می‌کرد)
- **Google OAuth**: کد دارد اما نیاز به تنظیم در Supabase Dashboard (Client ID/Secret)
- **RLS policies**: بررسی نشده در fondo
- **Sync**: دستگاه‌ها همگام نشده (local 0 remote 30)
- **مobil confirmation**: هنوز پیاده نشده (روز ۲ فاز A)
- **Telegram bot**: پیاده‌نشده برای تأیید سریع پرداخت
- **AI quota**: surateh ۲۵ هزار تومانی توسط Edge Function مدیریت می‌شود (فِلِکی در premium.test.ts)

## شروع‌نشده
- **پرداخت**: کارت به کارتзова (تابع سروری pripared اما فعال نشده)
- **دونیت**: UI و 기능stalle نشده
- **AI**: مدل‌های Google پارک شده (کار نمی‌کنند); مدل‌های OpenRouter/Groq به‌درس
- **توزیع**: اپ در السوق اصلی déploy نشده
- **ربات تلگرام**: pripared for notification but not deployed

## ریسک‌های فوری
1. **waqae 30 commit remote ahead** ⇒ باید merge یا rebase safe انجام شود (reset --hard ممنوع)
2. **Google OAuth** تا كونفیگashboard کامل نشود، login guest-only می‑ماند
3. **tempEmailBlacklist**✅covered by tests
4. **MCP Supabase** تنظیم نشده ⇒ authStore fallback به guest mode

## checkpoint بعدی کوچک
`docs: sync local repo with origin main (safe merge, no reset --hard)` + `update PROJECT-STATUS with fetch results`
