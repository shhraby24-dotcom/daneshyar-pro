# Graph Report - daneshyar-pro  (2026-12-01)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1709 nodes · 3656 edges · 108 communities (76 shown, 32 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 77 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `bf9b7c40`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- AIQuizService.ts
- NotesView.ts
- SoundManager
- package.json
- DashboardView.ts
- iconHTML
- PremiumView.ts
- AISummaryService.ts
- toPersianDigits
- createIcon
- PremiumView.ts
- StateManager
- Layout
- StateManager
- DatabaseService
- DatabaseService
- Button.ts
- Layout
- main.ts
- compilerOptions
- dateFormatter.ts
- Logger
- Router
- steps
- Errors.ts
- steps
- 📋 تصمیمات فنی پروژه دانش‌یار پرو
- SpacedRepetitionSystem
- Card.ts
- LandingView.ts
- State.ts
- AppError
- main.ts
- ErrorHandler
- Toast.ts
- Database.ts
- StreakService
- Router.ts
- SummarizerView.ts
- ModalManager
- ToastManager
- ModalManager
- ExampleInstrumentedTest.java
- Modal.ts
- پرامپت: ممیزی امنیتی (Security Audit)
- LegalView.ts
- پرامپت: بازبینی کد (Code Review)
- پرامپت: تولید پیام Commit هوشمند (Smart Commit)
- index.ts
- 🎯 MASTER PLAN — دانش‌یار پرو
- 🚨 مشکلات اصلی (به ترتیب اولویت)
- پرامپت: اسکن TODO/FIXME (Todo Scan)
- ExampleInstrumentedTest.java
- CONTEXT.md
- پرامپت: تولید Changelog
- ai.ts
- ۱۰ آبان ۱۴۰۵ (۱ نوامبر ۲۰۲۶)
- MEMORY.md
- تحلیل وابستگی Pomodoro به Router
- index.ts
- پرامپت: اسکن TODO/FIXME (Todo Scan)
- 🤖 ایجنت‌ها و نقش‌ها
- 🔐 امنیت (همیشه فعال)
- پرامپت: بازبینی کد (Code Review)
- پرامپت: تولید پیام Commit هوشمند (Smart Commit)
- 📋 چک‌لیست روزانه
- RULES.md
- deploy-ai-proxy.ps1
- deno.json
- پرامپت: تولید Changelog
- ai.ts
- ۱۰ آبان ۱۴۰۵ (۱ نوامبر ۲۰۲۶)
- فاز A: زیرساخت حیاتی (هفته ۱)
- MEMORY.md
- 📈 سیستم گزارش‌دهی
- gradlew
- 🔍 تحلیل گراف (Graphify)
- 🔄 تاریخچه به‌روزرسانی‌ها
- ۴. قوانین سخت‌گیرانه
- ۲. اهداف اصلی
- RULES.md
- deploy-ai-proxy.ps1
- getDatabase
- CLAUDE.md
- ISSUES.md
- ۱۱. معیارهای موفقیت
- capacitor.build.gradle
- android/build.gradle
- capacitor.settings.gradle
- settings.gradle
- variables.gradle
- vite-env.d.ts
- capacitor.build.gradle
- capacitor.settings.gradle
- settings.gradle
- variables.gradle
- sw.js

## God Nodes (most connected - your core abstractions)
1. `iconHTML()` - 89 edges
2. `toPersianDigits()` - 79 edges
3. `createIcon()` - 69 edges
4. `createButton()` - 57 edges
5. `getToast()` - 54 edges
6. `getInstance()` - 50 edges
7. `getDatabase()` - 48 edges
8. `SoundManager` - 43 edges
9. `DatabaseService` - 43 edges
10. `getRouter()` - 39 edges

## Surprising Connections (you probably didn't know these)
- `قدم‌های بعدی` --references--> `getClient()`  [INFERRED]
  .ai/reports/c1-analysis.md → src/services/AuthService.ts
- `ممنوعیت‌ها` --references--> `escapeHtml()`  [INFERRED]
  AGENTS.md → src/ui/components/Modal.ts
- `Workaround های فعلی` --references--> `escapeHtml()`  [INFERRED]
  .ai/hack.md → src/ui/components/Modal.ts
- `الگوهای کدنویسی` --references--> `activatePremium()`  [INFERRED]
  AGENTS.md → src/services/Premium.ts
- `معماری` --references--> `Router`  [INFERRED]
  AGENTS.md → src/core/Router.ts

## Import Cycles
- None detected.

## Communities (108 total, 32 thin omitted)

### Community 0 - "AIQuizService.ts"
Cohesion: 0.05
Nodes (67): احراز هویت و سهمیه, جریان احراز هویت, سطوح کاربر, سیستم سهمیه, getDatabase(), DifficultyResult, estimateCardDifficulty(), getOrCreateDeviceId() (+59 more)

### Community 1 - "NotesView.ts"
Cohesion: 0.06
Nodes (58): appendHighlighted(), appendInline(), applyFilter(), applyMarkdown(), CATEGORIES, CATEGORY_STYLES, clearDraft(), countWords() (+50 more)

### Community 2 - "SoundManager"
Cohesion: 0.07
Nodes (13): AmbientNodes, AmbientResult, AmbientSoundId, AmbientSoundInfo, CustomSound, getSoundManager(), logger, NotificationSoundId (+5 more)

### Community 3 - "package.json"
Cohesion: 0.05
Nodes (42): DOCS, getLegalDoc(), getLegalDocs(), LegalDoc, LegalDocId, LegalSection, BUTTON_SIZES, ButtonGroupOptions (+34 more)

### Community 4 - "DashboardView.ts"
Cohesion: 0.05
Nodes (24): Community های ضعیف گراف, Debt فنی و Workaround ها, Edge Function drift, P1 (بحرانی), P2 (مهم), P3 (کم), TODO های مهم, Workaround های فعلی (+16 more)

### Community 5 - "iconHTML"
Cohesion: 0.06
Nodes (41): config, dependencies, @capacitor/android@^8.5.0, @capacitor/cli@^8.5.0, @capacitor/core@^8.5.0, dexie@^4.4.4, lottie-web@^5.13.0, lucide@^1.33.0 (+33 more)

### Community 6 - "PremiumView.ts"
Cohesion: 0.13
Nodes (36): Sync, getRouter(), getState(), saveUserKeys(), getCurrentUser(), signOut(), getLastSync(), isSyncAvailable() (+28 more)

### Community 7 - "AISummaryService.ts"
Cohesion: 0.13
Nodes (33): نکات مهم, activatePremium(), deactivatePremium(), formatToman(), getPremiumDaysLeft(), getPremiumExpiry(), getPremiumPlan(), isPremium() (+25 more)

### Community 8 - "toPersianDigits"
Cohesion: 0.12
Nodes (34): getRemainingQuota(), getTier(), checkAIQuota(), getQuotaInfo(), QuotaCheckResult, BUTTON_VARIANTS, createTextarea(), hidePaywall() (+26 more)

### Community 10 - "PremiumView.ts"
Cohesion: 0.13
Nodes (35): friendlyAIError(), getModal(), addXP(), ai, burstConfetti(), correctAnswerText(), createQuizView(), confirmFinish() (+27 more)

### Community 11 - "StateManager"
Cohesion: 0.08
Nodes (25): EVENTS, FocusTrack, getFocusAudio(), TRACKS, ICON_MAP, logger, renderIconPreview(), DEFAULTS (+17 more)

### Community 12 - "Layout"
Cohesion: 0.13
Nodes (9): appendHighlighted(), openSearchPalette(), addItem(), close(), group(), move(), paint(), run() (+1 more)

### Community 14 - "DatabaseService"
Cohesion: 0.08
Nodes (21): getInstance(), LOG_COLORS, LOG_LEVELS, LogColor, LogEntry, LoggerOptions, LogLevel, purgeDemoData() (+13 more)

### Community 15 - "DatabaseService"
Cohesion: 0.18
Nodes (28): createIcon(), iconHTML(), createButton(), buildGuestButton(), buildLoggedIn(), buildVerify(), createChallengeCard(), render() (+20 more)

### Community 16 - "Button.ts"
Cohesion: 0.07
Nodes (27): compilerOptions, allowImportingTsExtensions, baseUrl, forceConsistentCasingInFileNames, isolatedModules, lib, module, moduleDetection (+19 more)

### Community 18 - "main.ts"
Cohesion: 0.11
Nodes (22): getChallengesWithStatus(), eventBus, getStreakService(), HeatmapDay, logger, Milestone, MILESTONE_MESSAGES, MilestoneCelebration (+14 more)

### Community 20 - "dateFormatter.ts"
Cohesion: 0.11
Nodes (20): animateValue(), easeOutCubic(), format(), frame(), appendIconSmart(), CARD_PADDINGS, CARD_VARIANTS, CardOptions (+12 more)

### Community 21 - "Logger"
Cohesion: 0.09
Nodes (22): runs-on, steps, COMMIT_MSG, JOB_STATUS, RUN_URL, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID, jobs (+14 more)

### Community 22 - "Router"
Cohesion: 0.16
Nodes (21): getAuthStore(), isSupabaseEnabled(), createFormGroup(), afterLogin(), buildCloudNote(), buildCredentialsForm(), buildDivider(), buildForgot() (+13 more)

### Community 23 - "steps"
Cohesion: 0.11
Nodes (20): AIServiceErrorOptions, AppErrorOptions, ERROR_CATEGORIES, ERROR_CODES, ERROR_SEVERITY, ErrorCategory, ErrorCode, errorHandler (+12 more)

### Community 25 - "steps"
Cohesion: 0.14
Nodes (18): Community پیشنهادی ۱: AI Services — **توصیه: ادغام نشود**, AI_TIMEOUT_MS, AIQuizService, AIResult, AITier, cacheKey(), GenerateHooks, getAIQuizService() (+10 more)

### Community 26 - "📋 تصمیمات فنی پروژه دانش‌یار پرو"
Cohesion: 0.14
Nodes (3): تغییرات اعمال‌شده, ریسک‌ها و Mitigation, EventBus

### Community 27 - "SpacedRepetitionSystem"
Cohesion: 0.10
Nodes (20): jobs, update-graph, name, on, push, schedule, workflow_dispatch, permissions (+12 more)

### Community 28 - "Card.ts"
Cohesion: 0.10
Nodes (20): jobs, security-scan, name, on, schedule, workflow_dispatch, permissions, contents (+12 more)

### Community 29 - "LandingView.ts"
Cohesion: 0.22
Nodes (19): SUPABASE_ANON_KEY, SUPABASE_ENABLED, SUPABASE_URL, authRedirectUrl(), AuthSessionInfo, emitAuthEvent(), fail(), getClient() (+11 more)

### Community 30 - "State.ts"
Cohesion: 0.10
Nodes (15): AppInfo, AppState, DEFAULT_STATE, eventBus, Flashcard, logger, LS_KEYS, PERSIST_KEYS (+7 more)

### Community 31 - "AppError"
Cohesion: 0.10
Nodes (20): [1405/06] بسته‌ی سخت‌سازی قبل از دمو, [1405/06] لندینگ نهایی, تصمیم: Rate Limiting به جای Daily Quota, تصمیم: شعله‌ی Streak با Lottie, تصمیم ۱: Vite به جای Webpack, تصمیم ۱: امنیت اشتراک با Edge Function, تصمیم ۱۰: Capacitor به جای Electron (برای Mobile), تصمیم ۲: TypeScript با strict mode (+12 more)

### Community 33 - "ErrorHandler"
Cohesion: 0.17
Nodes (16): getInstance(), bootstrap(), createComingSoonView(), logger, registerViews(), router, showFatalError(), state (+8 more)

### Community 34 - "Toast.ts"
Cohesion: 0.16
Nodes (17): getActiveSessions(), getSession(), logger, PaymentResult, requestPayment(), Plan, clearPendingRef(), getMyReferralCode() (+9 more)

### Community 35 - "Database.ts"
Cohesion: 0.11
Nodes (14): EventBusOptions, EventBusStats, EventCallback, EventObject, HistoryFilter, Listener, logger, SubscriptionOptions (+6 more)

### Community 36 - "StreakService"
Cohesion: 0.11
Nodes (7): AIServiceError, AppError, NetworkError, NotFoundError, PermissionError, StorageError, TimeoutError

### Community 38 - "SummarizerView.ts"
Cohesion: 0.18
Nodes (15): AIPreserved, AISelfTest, AISummary, AISummaryOptions, AISummaryResult, AISummarySection, cacheKey(), getAISummary() (+7 more)

### Community 39 - "ModalManager"
Cohesion: 0.14
Nodes (12): CheckboxOptions, createInput(), createPasswordInput(), createSearchInput(), FormGroupOptions, InputOptions, PasswordInputOptions, RadioOptions (+4 more)

### Community 41 - "ModalManager"
Cohesion: 0.19
Nodes (12): Achievement, DbFlashcard, DbNote, DbQuizResult, DbStats, DbStudySession, logger, LS_KEYS (+4 more)

### Community 43 - "Modal.ts"
Cohesion: 0.14
Nodes (12): AnalysisResult, DIFFICULTY_LEVELS, DifficultyLevel, GenerateOptions, getQuizGenerator(), logger, QUESTION_TYPES, QuizHistoryEntry (+4 more)

### Community 45 - "LegalView.ts"
Cohesion: 0.14
Nodes (12): AfterEachHook, BeforeEachHook, DEFAULT_ROUTES, eventBus, logger, NavigateOptions, NavigationEvent, RouteConfig (+4 more)

### Community 46 - "پرامپت: بازبینی کد (Code Review)"
Cohesion: 0.22
Nodes (12): getSnapshot(), listeners, logger, propagateDeletes(), pullTable(), pushTable(), saveSnapshot(), setStatus() (+4 more)

### Community 47 - "پرامپت: تولید پیام Commit هوشمند (Smart Commit)"
Cohesion: 0.18
Nodes (10): Challenge, ChallengeCategory, CHALLENGES, ChallengeStatus, logger, longestConsecutiveStudyDays(), CATEGORY_META, createChallengesView() (+2 more)

### Community 48 - "index.ts"
Cohesion: 0.15
Nodes (11): getSummarizer(), LEVEL_RATIOS, logger, PERSIAN_STOPWORDS, ScoredSentence, SIGNAL_SCORES, SIGNAL_WORDS, SignalCategory (+3 more)

### Community 50 - "🚨 مشکلات اصلی (به ترتیب اولویت)"
Cohesion: 0.15
Nodes (12): Claude Chat — ایجنت دیپلوی, OpenCode — ایجنت جایگزین, Qwen — مدیر پروژه, ZCode — ایجنت کدنویسی, اتوماسیون‌ها, قوانین کلی برای همه ایجنت‌ها, مدل‌های مورد استفاده, نقش‌ها (+4 more)

### Community 53 - "CONTEXT.md"
Cohesion: 0.26
Nodes (11): getToast(), createMicButton(), createNotesView(), deleteNote(), openZen(), close(), mkBarBtn(), onKey() (+3 more)

### Community 55 - "ai.ts"
Cohesion: 0.17
Nodes (10): ActiveModal, ConfirmOptions, eventBus, logger, ModalButton, ModalButtonType, ModalOptions, ModalSize (+2 more)

### Community 56 - "۱۰ آبان ۱۴۰۵ (۱ نوامبر ۲۰۲۶)"
Cohesion: 0.24
Nodes (9): CORS و CSP, XSS Prevention, الگوهای امن ✅, قوانین امنیتی دانش‌یار پرو, ممنوعیت‌های مطلق ❌, چک‌لیست امنیتی قبل از commit, محورهای بازبینی, آنچه باید بررسی شود (+1 more)

### Community 57 - "MEMORY.md"
Cohesion: 0.18
Nodes (10): [Low] <عنوان>, [Medium] <عنوان>, خروجی, روش کار, محدوده‌ی اسکن (فقط همین‌ها), موارد بررسی‌شده و سالم, نقش, هدف (+2 more)

### Community 58 - "تحلیل وابستگی Pomodoro به Router"
Cohesion: 0.20
Nodes (7): Dexie (IndexedDB), localStorage Keys, Migration, Supabase, افزودن جدول جدید, ساختار داده, DaneshyarDB

### Community 59 - "index.ts"
Cohesion: 0.20
Nodes (10): روز ۱-۲: صفحه فرود و مستندات قانونی, روز ۱-۳: ادغام هوش مصنوعی, روز ۳: ساخت و توزیع, روز ۴-۵: بهبود تجربه کاربری هوش مصنوعی, روز ۴-۵: بهبود نهایی رابط کاربری, روز ۶-۷: تست و بافر, روز ۶-۷: لانچ و نظارت, فاز C: ویژگی‌های هوش مصنوعی (هفته ۳) (+2 more)

### Community 60 - "پرامپت: اسکن TODO/FIXME (Todo Scan)"
Cohesion: 0.20
Nodes (4): Input Validation, corsHeaders, FALLBACK_MODELS, validateQuestion()

### Community 61 - "🤖 ایجنت‌ها و نقش‌ها"
Cohesion: 0.22
Nodes (8): AGENTS.md — دانش‌یار پرو, AI و Supabase, graphify, الگوهای کدنویسی, دستورها (تأییدشده), معماری, ممنوعیت‌ها, گردش کار

### Community 62 - "🔐 امنیت (همیشه فعال)"
Cohesion: 0.22
Nodes (8): Deployment, Types, فرمت Commit Message, قبل از commit, قبل از push, قبل از release, نکات Merge Conflicts, چک‌لیست‌ها

### Community 63 - "پرامپت: بازبینی کد (Code Review)"
Cohesion: 0.22
Nodes (8): ابزارها, فایل‌های مستندسازی, پلن جامع دانش‌یار پرو, ۱۲. منابع و فایل‌های مهم, ۱۳. قدم بعدی, ۷. مدل‌های هوش مصنوعی مورد استفاده, ۸. اتوماسیون‌ها, ۹. زمان‌بندی کلی

### Community 64 - "پرامپت: تولید پیام Commit هوشمند (Smart Commit)"
Cohesion: 0.22
Nodes (8): Event 1: `EVENTS.UI_NAVIGATE` (موجود، بدون تغییر), Event 2: `router:navigated` (موجود، رشته‌ی خام در `Router.ts:341`), Event های پیشنهادی, تحلیل وابستگی Pomodoro به Router, توصیه نهایی, جدول فراخوانی‌های Router, خلاصه اجرایی, قدم‌های بعدی

### Community 65 - "📋 چک‌لیست روزانه"
Cohesion: 0.22
Nodes (8): تست‌ها, جمع‌بندی و اقدام بعدی, خروجی, دامنه‌ی بازبینی, نقش, نکات مثبت (اختیاری و کوتاه), هدف, پرامپت: بازبینی کد (Code Review)

### Community 66 - "RULES.md"
Cohesion: 0.22
Nodes (8): روش کار, قالب پیام, قوانین سخت, نقش, نمونه‌ها, هدف, ورودی, پرامپت: تولید پیام Commit هوشمند (Smart Commit)

### Community 68 - "deno.json"
Cohesion: 0.25
Nodes (8): روز ۱: سرویس پرداخت کارت به کارت, روز ۲: ذخیره و تحلیل رسید, روز ۳: ربات تلگرام برای تأیید, روز ۴: سیستم ضد کلاهبرداری, روز ۵: اشتراک پریمیوم و محدودیت‌ها, روز ۶: رابط کاربری پرداخت, روز ۷: سیستم دونیت + تست نهایی, فاز B: درآمد و ضد کلاهبرداری (هفته ۲)

### Community 69 - "پرامپت: تولید Changelog"
Cohesion: 0.25
Nodes (7): خروجی, دامنه, روش کار, قوانین سخت, نقش, هدف, پرامپت: اسکن TODO/FIXME (Todo Scan)

### Community 70 - "ai.ts"
Cohesion: 0.39
Nodes (6): BLACKLIST, BLACKLIST_SIZE, getBlacklistedDomains(), isTempEmail(), normalizeDomain(), TEMP_EMAIL_DOMAINS

### Community 71 - "۱۰ آبان ۱۴۰۵ (۱ نوامبر ۲۰۲۶)"
Cohesion: 0.29
Nodes (6): اطلاعات پایه, فایل‌های کلیدی, مسیرهای اصلی, معماری فنی, وابستگی‌های اصلی, وضعیت فعلی

### Community 72 - "فاز A: زیرساخت حیاتی (هفته ۱)"
Cohesion: 0.29
Nodes (6): بعد از Refactor, خلاصه, درس‌های آموخته‌شده, قبل از Refactor, نتیجه, گزارش موفقیت EventBus Refactor

### Community 73 - "MEMORY.md"
Cohesion: 0.29
Nodes (6): خروجی, روش کار, قوانین سخت, نقش, هدف, پرامپت: تولید Changelog

### Community 74 - "📈 سیستم گزارش‌دهی"
Cohesion: 0.29
Nodes (6): AI_CONFIG, AI_KEYS_LS, AI_LIMITS, AI_USAGE_LS, AITier, PREMIUM_LS

### Community 75 - "gradlew"
Cohesion: 0.33
Nodes (5): مشکلات, کارهای انجام‌شده, کارهای فردا, یادداشت‌های مهم, ۱۰ آبان ۱۴۰۵ (۱ نوامبر ۲۰۲۶)

### Community 76 - "🔍 تحلیل گراف (Graphify)"
Cohesion: 0.33
Nodes (6): روز ۱-۲: احراز هویت, روز ۳: امنیت داده‌ها, روز ۴-۵: همگام‌سازی داده‌ها, روز ۶: تأیید نهایی تابع سروری, روز ۷: بافر و رفع مشکلات, فاز A: زیرساخت حیاتی (هفته ۱)

### Community 77 - "🔄 تاریخچه به‌روزرسانی‌ها"
Cohesion: 0.33
Nodes (5): تصمیمات مهم, راه‌حل اتصال, وضعیت فعلی, کارهای انجام‌شده, کارهای در حال انجام

### Community 78 - "۴. قوانین سخت‌گیرانه"
Cohesion: 0.33
Nodes (5): دستاوردها, مشکلات باز, مشکلات حل‌شده, هفته ۱ (۶ آبان ۱۴۰۵ - ۱۲ آبان ۱۴۰۵), کارهای هفته بعد

### Community 79 - "۲. اهداف اصلی"
Cohesion: 0.33
Nodes (5): @supabase/supabase-js@^2.112.2, @supabase/supabase-js, AuthListener, AuthSnapshot, logger

### Community 80 - "RULES.md"
Cohesion: 0.53
Nodes (4): sanitize_message(), smart-commit.sh script, show_message(), strip_ansi()

### Community 81 - "deploy-ai-proxy.ps1"
Cohesion: 0.40
Nodes (5): ایجنت دیپلوی, ایجنت کدنویسی, مدیریت پروژه, کاربر (صاحب پروژه), ۶. نقش‌ها

### Community 82 - "getDatabase"
Cohesion: 0.40
Nodes (5): ریسک ۱: حساب‌های فیک, ریسک ۲: جعل رسید, ریسک ۳: سوءاستفاده از اشتراک ۷ روزه, ریسک ۴: وابستگی زیاد به توسعه‌دهنده, ۵. ریسک‌ها و راه‌حل‌ها

### Community 83 - "CLAUDE.md"
Cohesion: 0.40
Nodes (5): قوانین امنیتی, قوانین توزیع, قوانین ضد کلاهبرداری, قوانین غیرقابل مذاکره, ۴. قوانین سخت‌گیرانه

### Community 84 - "ISSUES.md"
Cohesion: 0.40
Nodes (5): هدف ۱: نسخه واقعی با کاربر واقعی, هدف ۲: درآمد واقعی و پایدار, هدف ۳: جلوگیری از سوءاستفاده, هدف ۴: رضایت کاربر, ۲. اهداف اصلی

### Community 85 - "۱۱. معیارهای موفقیت"
Cohesion: 0.40
Nodes (4): دسترسی به فایل‌ها, قوانین غیرقابل مذاکره, نقش‌ها, گزارش‌دهی

### Community 87 - "capacitor.build.gradle"
Cohesion: 0.40
Nodes (4): compilerOptions, strict, imports, @supabase/supabase-js

### Community 88 - "android/build.gradle"
Cohesion: 0.50
Nodes (3): اولویت بالا 🔴, اولویت متوسط 🟡, اولویت پایین 🟢

### Community 89 - "capacitor.settings.gradle"
Cohesion: 0.50
Nodes (4): بلندمدت (۴ هفته), میان‌مدت (۲ هفته), کوتاه‌مدت (۱ هفته), ۱۱. معیارهای موفقیت

### Community 90 - "settings.gradle"
Cohesion: 0.50
Nodes (4): معماری فنی, وضعیت فعلی, پروژه, ۱. اطلاعات پایه

### Community 91 - "variables.gradle"
Cohesion: 0.50
Nodes (4): ۱۰ آبان ۱۴۰۵ (۱ نوامبر ۲۰۲۶), ۱۰. تاریخچه به‌روزرسانی‌ها, ۱۵ آبان ۱۴۰۵ (۶ نوامبر ۲۰۲۶), ۶ آبان ۱۴۰۵ (۲۸ اکتبر ۲۰۲۶)

## Knowledge Gaps
- **32 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `getInstance()` connect `DatabaseService` to `AIQuizService.ts`, `NotesView.ts`, `SoundManager`, `package.json`, `DashboardView.ts`, `PremiumView.ts`, `AISummaryService.ts`, `toPersianDigits`, `PremiumView.ts`, `StateManager`, `main.ts`, `Router`, `steps`, `steps`, `LandingView.ts`, `State.ts`, `ErrorHandler`, `Toast.ts`, `Database.ts`, `SummarizerView.ts`, `ModalManager`, `Modal.ts`, `LegalView.ts`, `پرامپت: بازبینی کد (Code Review)`, `پرامپت: تولید پیام Commit هوشمند (Smart Commit)`, `index.ts`, `ai.ts`, `۲. اهداف اصلی`?**
  _High betweenness centrality (0.112) - this node is a cross-community bridge._
- **Should `AIQuizService.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.054340396445659606 - nodes in this community are weakly interconnected._
- **Why does `escapeHtml()` connect `۱۰ آبان ۱۴۰۵ (۱ نوامبر ۲۰۲۶)` to `DashboardView.ts`, `پرامپت: ممیزی امنیتی (Security Audit)`, `LegalView.ts`, `compilerOptions`, `ai.ts`, `🤖 ایجنت‌ها و نقش‌ها`?**
  _High betweenness centrality (0.057) - this node is a cross-community bridge._
- **Should `NotesView.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.05632360471070148 - nodes in this community are weakly interconnected._
- **Why does `Logger` connect `DashboardView.ts` to `🤖 ایجنت‌ها و نقش‌ها`, `DatabaseService`?**
  _High betweenness centrality (0.049) - this node is a cross-community bridge._
- **Should `SoundManager` be split into smaller, more focused modules?**
  _Cohesion score 0.06578947368421052 - nodes in this community are weakly interconnected._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.05194805194805195 - nodes in this community are weakly interconnected._