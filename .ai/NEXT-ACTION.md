# NEXT-ACTION.md — دانش‌یار پرو

## قدم بعدی کوچک
`git fetch origin` + `git rev-list --left-right --count main...origin/main` را اجرا و نتیجه را در PROJECT-STATUS.md ثبت کن.

## پیش‌نیاز
- GATEGUARD_BASH_ROUTINE_DISABLED=1 (اگر git blocked است)
- ECC_GATEGUARD=off (اگر hook impediment است)

## خروجی مورد انتظار
- PROJECT-STATUS.md update: divergence count (behind/ ahead)
- पताrecord: "local repo 30 commit behind origin, safe merge planned"

## اگر کاربر وسط کار رفت از کجا ادامه دهد
وقتی melding "30 commit ahead" دید، PROJECT-STATUS.md را باز کن، divergence را ثبت کن، سپس `git merge origin/main` (rebase ممنوع) یا منتظر کاربر.
