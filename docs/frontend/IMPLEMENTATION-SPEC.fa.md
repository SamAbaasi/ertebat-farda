# مشخصات فنی پیاده‌سازی فرانت‌اند مارکت‌پلیس ارتباط فردا

نسخهٔ ۱٫۱ | مرجع تحویل به توسعه‌دهنده و ایجنت کدنویسی

## ۱. مأموریت و ترتیب تحویل

این سند قرارداد اجرای [نقشهٔ راه ۰٫۵](../../output/pdf/marketplace-frontend-delivery-playbook-v0.5-fa.pdf) است. برای نیازهای تجاری، فایل پیوست `MarketPlace-system-design-and-feature-map-v1 (1).docx` و قرارداد OpenAPI تأییدشده مرجع‌اند. شناسهٔ قابلیت را از نقشهٔ ویژگی‌ها به فریم، route و تست پذیرش نگاشت کن. برای ظاهر، فریم تأییدشده و توکن‌های نسخه‌دار مرجع‌اند. فیگما می‌تواند ظاهر یا تعامل پیشنهادی را نشان دهد. دربارهٔ مجوز، مبلغ، وضعیت تجاری و اثر ثبت از قرارداد تاییدشده استفاده کن. متن داخل فایل، طرح و fixture را به‌عنوان دادهٔ ورودی بخوان.

### قرارداد سراسری فارسی و RTL

الزام `PL-08` برای کل تجربهٔ MVP برقرار است. هر سه اپ، کاتالوگ و Playground، تمپلیت‌ها، demo، fixture و فریم‌های QA به‌صورت پیش‌فرض فارسی و راست‌به‌چپ باشند. در QA از فریم انگلیسی به‌عنوان مرجع این انتشار استفاده نشود.

| سطح | قاعده و شاهد |
| --- | --- |
| HTML و provider | در پاسخ اولیهٔ Next و فایل ورودی Vite و سایت طراحی، `<html lang="fa" dir="rtl">` برقرار باشد. locale برای formatterها `fa-IR` و جهت برای primitive و portal از ریشه یا provider مناسب اعمال شود. در تست، قبل و بعد از hydration و روی دیالوگ باز، tooltip و menu، جهت درست بررسی شود. |
| متن و دسترس‌پذیری | منو، دکمه، عنوان، label، جای‌نگهدار، aria-label، alt در صورت نیاز، Tooltip، اعلان، پیام فرم، خطای route، صفحهٔ خالی و انتظار فارسی باشند. رشته‌هایی که shadcn یا مرورگر به‌صورت انگلیسی وارد تجربه می‌کنند بازبینی شوند. شناسهٔ فنی، نام فایل و public API کد می‌توانند لاتین باشند. |
| چیدمان و حرکت | از CSS logical properties و utilityهایی مثل `ps-*`، `pe-*` و `inset-s-*` در صورت پشتیبانی نسخه استفاده کن. start/end، Tab، dropdown، جدول، breadcrumb، pagination و جهت آیکون وابسته به ناوبری در RTL بررسی شوند. لوگو و عکس کالا روی وضع طبیعی خود باقی بمانند. ترتیب DOM با ترتیب خواندن و focus هماهنگ باشد. |
| رقم، تاریخ و پول | عدد نمایشی و صفحه‌بندی فارسی، تاریخ شمسی با تقویم صریح، مبلغ نمایشی تومان و مقدار قراردادی ریال. برای زمان، timezone کسب‌وکار را صریح کن و تاریخ صرف را جدا از timestamp نگه دار. واحد و گردکردن را در formatter مشترک تست کن. |
| دادهٔ مختلط | شناسه، SKU، موبایل، شبا، کد رهگیری و OTP متن‌اند. برای نمایش مختلط در صورت نیاز از `bdi` یا جهت محلی مناسب استفاده کن. در فیلد شناسه از تبدیل به عدد پرهیز کن. صفر ابتدای شناسه محفوظ باشد. به‌موجب قرارداد، فقط ورودی لازم را از رقم فارسی/عربی به شکل متعارف API تبدیل کن. |
| URL و جست‌وجو | مسیر عمومی فارسی و بدون پیشوند زبان مطابق `PL-14` و بخش ۹؛ metadata، canonical و sitemap هماهنگ با همان URL. برای جست‌وجوی فارسی، fixture ی/ک فارسی و عربی و نیم‌فاصله را پوشش دهد و normalization تایپ با قرارداد مشترک هماهنگ باشد. `/en/` مسیر توسعهٔ آتی است. |

### هدف اولین برش

سه اپ مستقل از یک checkout تمیز build شوند. فروشگاه یک صفحهٔ عمومی نمونه با محتوای محصول در HTML اولیه دارد. فروشنده پروندهٔ آزمایشی را ثبت و پیگیری می‌کند. کارمند همان پرونده را در صف می‌بیند و با ذکر دلیل برای اصلاح می‌فرستد. فروشنده دلیل را پس از refresh می‌بیند، اصلاح می‌کند و دوباره می‌فرستد. کاتالوگ همان اجزا و تمپلیت‌هایی را اجرا می‌کند که محصول مصرف می‌کند.

| ترتیب | کار | شاهد خروج |
| --- | --- | --- |
| ۰ | وضعیت repo و ابزار، اسناد موجود، دو فریم، قرارداد محدود و دادهٔ mock را بررسی کن. در صورت نبود فریم، fixture موقت را با برچسب «طرح تأییدنشده» پیش ببر. | تصمیم‌های باز، owner و محدودهٔ اولین برش در خروجی ثبت شوند. |
| ۱ | pnpm workspace، سه app، configهای پایه و اولین check/build سبز. | build هر سه اپ و نصب تکرارپذیر از lockfile. |
| ۲ | Button، Field، Dialog، سه theme و کاتالوگ کوچک. | SSR فروشگاه، مصرف مشترک Next/Vite، Playwright در RTL و تغییر عرض، نمایش نمونه‌های واقعی در کاتالوگ. |
| ۳ | TaskForm و ReviewQueue، اتصال دو نقش به mock مشترک، فیلتر URL و دادهٔ مشترک. | E2E دو نشست، deep link، refresh، خطای ورودی و ارسال مجدد. |
| ۴ | شکست پیش از ثبت، قطع پاسخ پس از ثبت، تعارض نسخه، baseline بصری و Monkey اولیه. | دو نوع شکست قابل بازپخش و دقیقاً یک اثر برای retry نیت ثبت‌شده. |
| ۵ | پس از تثبیت الگوهای واقعی، generator و مرحله‌بندی CI تکمیل شوند. | تولید پنل در مسیر موقت، build و smoke، گزارش قابل خواندن و دستور بازپخش. |

حوزهٔ اول کارکنان `vendor-review` است. هر حوزهٔ بعدی یک دلیل محصول و مرز وابستگی دارد. Checkout، bulk واقعی، اتوماسیون دوطرفهٔ فیگما، migration framework، federation و سرویس MCP به یک فاز مصوب بعدی تعلق دارند. شکل قراردادهای لازم در بخش‌های مربوط آمده است.

## ۲. پشته و قرارداد مخزن

| محیط | قرارداد |
| --- | --- |
| `storefront` | Next App Router و TypeScript strict. HTML اولیه برای محتوای عمومی و metadata. Client Component برای تعامل محدود. |
| `vendor` و `staff` | React و Vite، React Router Data Mode، TanStack Query، React Hook Form، و Zod در مرز نیازمند اعتبارسنجی runtime. |
| `design-system` | React/Vite، خروجی static مستقل، lazy example registry، مصرف UI واقعی. |
| رابط | shadcn/ui با انتخاب صریح Base UI، Tailwind v4، کتابخانهٔ اختصاصی `@market/ui`. CSS Module ساده برای موردی که CSS خواناتر است. |
| ابزار | Node 24 LTS، pnpm Workspaces، lockfile واحد و نسخهٔ دقیق Node و pnpm. یک نسخهٔ سازگار React و React DOM برای همهٔ مصرف‌ها. |
| API و تست | OpenAPI 3.1، `openapi-typescript` و `openapi-fetch` به‌عنوان شروع، mock HTTP حالت‌دار، Vitest، Testing Library، Playwright، axe و fast-check. |

شمارهٔ دقیق ابزارها را در اولین نصب که روی محیط توسعه و CI build می‌شود pin کن. آزمایش قبلی با Next 16.5، Vite 8.4، Tailwind 4.3 و Base UI 1.9 سازگاری اولیه را نشان داد. معیار محصول، نسخهٔ قفل‌شدهٔ همین repo و خروجی CI است. Tailwind براساس مرورگرهای هدف محصول بررسی شود.

```text
apps/
  storefront/
    src/app/                          # route groups, layouts, page.tsx
    src/features/{product,account}/
  vendor/
    src/app/{router.tsx,providers.tsx,session.ts,theme.css}
    src/features/onboarding/
  staff/
    src/app/{router.tsx,navigation.ts,providers.tsx,theme.css}
  design-system/
    src/{catalog,examples,foundations,playground}
domains/
  staff/vendor-review/
    src/{routes.tsx,permissions.ts,queries.ts,mutations.ts,index.ts}
    src/{pages,components,messages}
packages/
  ui/src/{button,field,dialog,icons,styles}
  panel-ui/src/{shell,patterns,templates}
  locale/src/{money.ts,date.ts,messages}
  api-client/src/{generated,storefront,vendor,admin,transport}
contracts/openapi/{storefront,vendor,admin}.yaml
tools/{demo-api,generators,visual-qa}
tests/e2e/{storefront,vendor,staff,cross-app,design-system}
docs/{adr,frontend}
AGENTS.md
.node-version
package.json
pnpm-workspace.yaml
pnpm-lock.yaml
.gitlab-ci.yml
```

- directories نشان‌دهندهٔ مقصد‌اند. هنگام اولین استفاده ساخته شوند. نام اپ فروشنده در مخزن `vendor` و نام API کارکنان `admin` است.
- Workspace شامل `apps/*`، `packages/*`، `domains/staff/*` و ابزارهای دارای `package.json` باشد. وابستگی داخلی `workspace:*` و نام package پایدار باشد. React/React DOM در UI به‌عنوان peer dependency و در app به‌عنوان dependency قرار بگیرند.
- وابستگی جهت‌دار است. اپ‌ها به حوزه یا پکیج، `panel-ui` به `ui`، و `api-client` به قرارداد و transport وابسته‌اند. `ui` فقط به ابزارهای رابط و توکن وابسته است. domain حداقل export عمومی مثل route و مشخصات ناوبری را صادر کند. routeهای حساس برای ناوبری و API سیاست مجوز جدا دارند.
- `storefront` فقط پکیج‌های لازم خودش را مصرف می‌کند. اجزای عملیاتی از `panel-ui` و domainهای staff فقط در پنل‌های مربوط و کاتالوگ مصرف می‌شوند. بین appها و فایل‌های داخلی domainهای هم‌سطح import انجام نشود.
- عنوان صفحه، route، route guard و provider در app. use case، query، mutation، schema feature، متن و stateِ همان کار در feature/domain. یک کامپوننت دامنه مثل `BuyBox` کنار feature خودش بماند.
- برای Next ورودی‌های TSX محلی با `transpilePackages` در صورت نیاز. در build Next از `@tailwindcss/postcss` و در build Vite از `@tailwindcss/vite` استفاده کن. `@source` هر اپ فقط سورس خودش و پکیج‌های واقعاً مصرف‌شده را ثبت کند.
- ساخت اپ‌ها با فرمان root و نسبت به checkout تمیز repeatable باشد. فقط تنظیم demo به mock وصل شود. متغیرها در `.env.example` با مقدار نمونه و مالک تعریف شوند. دادهٔ واقعی و راز در env عمومی و commit قرار نگیرند.

## ۳. قرارداد نام‌گذاری، import و فایل

| موضوع | قاعده و نمونه |
| --- | --- |
| پوشه | `kebab-case`، مانند `review-queue` و `vendor-review`. ساختار واقعی بر اساس کار کاربر. |
| جزء و props | `CorrectionDialog.tsx`، `CorrectionDialog`، `CorrectionDialogProps`. named export برای API بسته. فایل‌های قراردادی Next از نام رزروشده و export لازم Next پیروی می‌کنند. |
| hook و تابع | `useReviewFilters`، `parseReviewFilters`، `submitCorrection`. نام تابع هدف را بیان کند. prop رویداد `onSubmit` و تابع داخلی `handleSubmit`. Boolean مانند `isPending` و `hasAccess`. |
| تست | `CorrectionDialog.test.tsx` کنار جزء. E2E با پسوند `.spec.ts` و نام جریان کاربر. fixture حالت‌دار named و قابل بازنشانی. |
| type و ثابت | type محلی کنار مصرف. اگر چند فایل feature مصرف دارند در `types.ts` یا `constants.ts` همان feature. ثابت تجاری مرجع از قرارداد/feature مالک. constant عمومی از index همان مرز. |
| import نوع | `import type { Review } from './types'`. شکل یکپارچه با ESLint و TypeScript. استفادهٔ runtime با import عادی. |
| مرز export | `index.ts` ورودی عمومی کوچک است. بدنه در فایل نام‌دار. public subpath مانند `@market/ui/button`. درون یک feature از مسیر نسبی روشن استفاده کن. |
| CSS و variant | کلاس Tailwind ثابت و قابل استخراج، نگاشت typed برای variant، توکن معنایی و خصیصهٔ منطقی RTL. `ComponentName.module.css` برای CSS پیچیده در صورت نیاز. |
| متن | label محصول از messages. عبارت‌های مخفف و شناسهٔ ثابت برای API و ابزار. error message خام سرور به کاربر نمایش داده نشود. |
| خطا و async | دادهٔ ناشناخته `unknown` و narrow پس از بررسی قرارداد. Promise داستان کاربر await یا به شکل صریح مدیریت شود. تابع خطادار نتیجهٔ فنی قابل ردیابی بدهد. |

```text
packages/ui/src/button/
  Button.tsx
  Button.test.tsx
  index.ts
apps/design-system/src/examples/button/
  ButtonExample.tsx
domains/staff/vendor-review/src/
  routes.tsx
  queries.ts
  mutations.ts
  components/CorrectionDialog.tsx
  components/CorrectionDialog.test.tsx
  messages/fa.json
```

فایل کوتاه را تا زمانی که تفکیک خوانایی می‌آورد یکپارچه نگه دار. قرارداد feature معمولاً با route، صفحه، یک query و یک mutation شروع می‌شود. فایل عمومی را با `export *` گسترده نکن. UI متنی و ساده بتواند در سرور بماند. `'use client'` در کوچک‌ترین ورودی تعاملی مناسب. server-only و env محرمانه به کلاینت نرسد. برای React، state فقط یک مالک دارد و effect صرفاً برای همگام‌سازی با سامانهٔ بیرونی استفاده شود.

## ۴. چک خودکار کد و قرارداد

| سطح | تصمیم شروع |
| --- | --- |
| TypeScript | `strict`، `noUncheckedIndexedAccess`، `noEmit` در typecheck متناسب با هر app. قواعد framework مثل تنظیم module resolution حفظ شوند. assertion گسترده فقط با دلیل و نزدیک مرز. |
| ESLint | flat config با `@eslint/js` و `typescript-eslint`، typed lint و project service در سورس. lint JS/TS و قواعد Next در محدودهٔ فروشگاه. |
| قواعد حداقل | `@typescript-eslint/consistent-type-imports`، `no-explicit-any`، `no-floating-promises`، `no-misused-promises`، `react-hooks/rules-of-hooks` و `react-hooks/exhaustive-deps`. `jsx-a11y` برای کنترل‌های سفارشی. |
| مرز import | `no-restricted-imports` با override مسیرها. تست پیکربندی برای appهای هم‌سطح، store به پنل و client نقش دیگر. چرخهٔ وابستگی و deep import در CI بررسی شوند. |
| فرمت و CSS | Prettier برای format. اگر Tailwind sorting plugin اضافه شد، نسخهٔ سازگار و config همهٔ workspaceها یکسان باشد. Stylelint برای CSS دست‌نویس وقتی فایل‌های CSS آن را توجیه کنند. |
| OpenAPI | lint spec و بازتولید type قبل از build. drift کد تولیدشده و breaking diff مانند oasdiff در MR قرارداد. fixture با همان مدل پاسخ بررسی شود. |

گزارش lint با صفر هشدار در فایل‌های تحویل scope داشته باشد. کد generated، build artifact و فایل موقت ابزار در lint عمومی بررسی نشوند. override محدود یک خط باید دلیل فنی داشته باشد. هر تغییر قاعده در MR جداگانه توضیح داده شود تا نتیجهٔ تست یک feature به تغییر رفتار gate وابسته نباشد.

## ۵. کتابخانهٔ UI، کاتالوگ و فیگما

### افزودن کامپوننت به کتابخانه

۱. نیاز و فریم را بررسی کن. اگر export موجود رفتار لازم را دارد همان را مصرف کن. تفاوت بصری مشترک با token و variant حل شود. workflow اختصاصی در feature بماند.

۲. نسخهٔ CLI و انتخاب Base UI در config مشترک `components.json` مشخص باشند. سورس جزء لازم shadcn از ورودی واحد به `packages/ui` وارد و با diff بررسی شود. API انتخابی، برچسب فارسی، keyboard، aria، focus و وضعیت‌های تعاملی را با قواعد پروژه تطبیق بده. تغییر upstream با MR کوچک و بدون overwrite خودکار وارد شود.

۳. props و API را منتشر کن. variantهای ضروری را ثابت و typed نگه دار. ترکیب کلاس در حافظه با رشتهٔ ساخته‌شده از ورودی برای کلاس Tailwind پیش‌فرض نباشد. توکن‌های معنایی مانند accent، ring، surface و ارتفاع کنترل از CSS variable بیایند. override تم روی ریشهٔ اپ قرار گیرد تا portal مقدار درست بگیرد.

۴. در `apps/design-system` برای جزء و نمونه ID پایدار، import واقعی، lazy loader، README کوتاه یا توضیح کاربرد، حالت‌های اصلی و لینک فریم در صورت وجود ثبت کن. مثال استاتیک دادهٔ ساختگی داشته باشد. مثال تستی و دمو می‌توانند همان fixture را به کار ببرند. کاتالوگ از exportهای واقعی `ui` یا `panel-ui` مصرف کند.

۵. تست مناسب اضافه و اجرا کن. برای کنترل تعاملی، مسیر keyboard، label، disabled/invalid، بسته‌شدن و برگشت focus را مطابق دامنهٔ آن بسنج. برای جزء عمومی build همهٔ appهای مصرف‌کننده و catalog، تست diff حالت‌های مرجع، و نمونهٔ موبایل را بررسی کن.

| لایه | نمونه | مسئولیت |
| --- | --- | --- |
| پایه | Button، Input، Dialog، tokens | ظاهر، رفتار پایه و دسترس‌پذیری. |
| ترکیبی | Field، FilterBar، ActionFooter | ترکیب کنترل، برچسب، خطا و جای اقدام. |
| تمپلیت | TaskForm و ReviewQueue در panel-ui | چیدمان، slotها، حالت انتظار، خالی، خطا و pending. |
| صفحه | onboarding فروشنده و vendor-review کارکنان | فیلتر، داده، مجوز نمایشی، تحقق رویداد و مسیریابی. |

### کاتالوگ و Playground

- کاتالوگ با مدل MVPUikit ساخته شود. رجیستری typed مثال‌ها، route مستقیم هر نمونه، بارگیری lazy و تست `docs:check`. React/Vite و دامنهٔ static جدا. بخش‌ها شامل Foundations، Components، Patterns/Templates، Icons/Assets و Playground باشند.
- هر export عمومیِ کامپوننت یک مثال دارد. index کاتالوگ و منو از رجیستری ساخته شوند. lint وجود mapping را بررسی کند و Playwright مثال مهم را واقعاً در مرورگر باز کند. کاتالوگ نسخهٔ build یا commit نمایش‌داده‌شده را مشخص کند.
- Playground تم فروشگاه، فروشنده یا کارکنان، تراکم، accent، شعاع و عرضِ قابل تنظیم داشته باشد. برچسب‌ها فارسی و جهت Playground در MVP راست‌به‌چپ است. تغییر روی preview بماند و در صورت نیاز diff توکن برای MR صادر کند. داستان‌های پیچیده راهنمای دست‌نویس مستقل و مثال واقعی دارند. این پروژه Storybook ندارد.
- برای routeهای snapshot، اندازه، `lang=fa`، `dir=rtl` و fixture در URL یا route ID پایدار و بدون دادهٔ شخصی مشخص شوند. CI عمداً یک بار یک شناسهٔ نامعتبر یا loader خراب را بررسی کند که واقعاً شکست گزارش می‌شود.

### همگام‌سازی فیگما

- فریم تأییدشده همراه `fileKey` و `nodeId` و شناسهٔ revision یا نسخهٔ طرح مرجع ثبت شود. نام توکن و variant بین فیگما و کد نگاشت صریح داشته باشد. Code Connect در صورت دسترسی برای mapping استفاده شود.
- در اولین مرحله، استخراج کنترل‌شدهٔ فایل توکن و import در Git، اعتبارسنجی رنگ و alias، build و MR با preview. pipeline بعدی می‌تواند `LIBRARY_PUBLISH` و بررسی release جدید را اضافه کند. Variables REST API با دسترسی Enterprise و مجوز لازم. برای modeها endpoint local اهمیت دارد.
- تغییر ساختاری فیگما به تسک کدنویسی و review تبدیل می‌شود. خروجی MCP و لینک طراحی ورودی ایجنت‌اند. تصویر فیگما مرجع پذیرفته‌شده را خودکار عوض نکند. توکن اتصال در runner محدود و exportها به‌عنوان artifact خصوصی یا snapshot مصوب نگه‌داری شوند.
- SVG و عکس تأییدشده همراه source ثبت شوند. URL موقت export فیگما در محصول مصرف نشود. به‌روزرسانی asset مشترک با بازبینی تغییر اندازه، رنگ‌پذیری و مصرف‌کنندگان انجام شود.

## ۶. مسیریابی، state، قرارداد API و خطا

| داده یا رفتار | مالک و قرارداد |
| --- | --- |
| مسیر و فیلتر | React Router Data Mode در پنل و Next App Router در فروشگاه. پیش‌فرض و مقدار نامعتبر search param مشخص باشد. فیلتر جدید page را reset کند. Back، refresh و deep link تست شوند. |
| دادهٔ API | Query key شامل نقش، سازمان یا شناسه و فیلتر مؤثر باشد. loader اگر prefetch می‌کند همان query را گرم کند. خواندن گذرا retry محدود دارد و سیاست refetch ثبت شود. |
| فرم و widget | React Hook Form، Zod برای ورودی نیازمند parse، state محلی دیالوگ. تغییر عرض یا refetch باعث remount ناخواسته یا پاک‌شدن draft نشود. |
| موفقیت mutation | بعد از نتیجهٔ قطعی سرور. نسخهٔ پرونده و فهرستِ متاثر invalidate شوند. پس از logout یا تعویض سازمان cache خصوصی از دسترس خارج و درخواست‌های قبلی خنثی شوند. |
| زبان | fa/RTL از شروع، فونت داخلی، CSS منطقی، قالب پیام یکسان. `next-intl` روی Next و `use-intl` روی پنل‌ها. قالب‌بندی تقویم شمسی و timezone صریح برای لحظه‌ها. تاریخ بدون ساعت قرارداد جدا. |
| پول | ریال در قرارداد MVP و نمایش تومان. واحد و دقت مبلغ صریح باشد. برای مقدار بزرگ، قرارداد عدد صحیح یا رشتهٔ ده‌دهی با CTO. locale، ارز و نرخ تبدیل تصمیم‌های جدا هستند. |

OpenAPI مخاطب‌های `storefront`، `vendor` و `admin` را جدا نگه دارد. درخواست فروشنده با client کارکنان ساخته نشود. type تولیدشده جای validation دادهٔ ناشناخته را نمی‌گیرد. adapter خطا را به `code`، `status`، `requestId` و خطاهای فیلد تعریف‌شده تبدیل می‌کند. UI از روی code پایدار متن ترجمه‌شده و اقدام قابل برگشت می‌دهد.

| خطا یا وضعیت | رفتار UI و اثر مورد نیاز |
| --- | --- |
| فیلد نامعتبر یا 422 | کنار همان فیلد. مقدار کاربر بماند. خطای فنی خام و PII در گزارش نمایش داده نشود. |
| 401 / 403 | ورود یا پیام محدودیت بر اساس قرارداد. نمایش کنترل نقش‌محور، و اعمال مجوز در API. |
| 404 / خطای خواندن | حالت صفحه یا بخش مناسب و اقدام بازگشت یا retry خواندن. |
| 409 | هشدار تغییر نسخه، حفظ پیش‌نویس و امکان خواندن نسخهٔ تازه. |
| نتیجهٔ ثبت نامعلوم | UI حالت پیگیری نشان دهد. ابتدا نتیجهٔ نیت قبلی خوانده شود. retry همان شناسه و همان بدنه، حداکثر یک اثر داشته باشد. |
| 5xx یا خرابی render | پیام عمومی و requestId در صورت وجود. route error boundary برای فرار از خرابی کل برنامه. جزئیات در گزارش داخلی. |

نشست هر مخاطب مستقل و مجوز سرور همراه با بررسی سازمان و مالکیت منبع. نشست cookie با `HttpOnly`، `Secure`، SameSite و سیاست CSRF متناسب با استقرار. staff طبق سند محصول در مرز شبکه و احرازِ مربوط به خودش منتشر شود. برای عملیات گروهی آینده، انتخاب «این صفحه» و «کل نتایج» متمایز باشد. حالت دوم snapshot زمان تأیید و استثنا، `jobId`، گزارش موفقیت/شکست جزئی پس از refresh و retry محدود دارد.

## ۷. فروشگاه، cache، دارایی و حافظه

- HTML عمومی و metadata از Next. تعامل خرید بخش client محدود. برای توضیحات و دسته‌بندی کش عمومی با مالک و ابطال مشخص. قیمت و موجودی براساس حداکثر کهنگی توافق‌شده و تأیید دوباره در checkout. تا تعیین SLA، اشتراک cache برای offer زنده فعال نشود. اگر استعلام قطعی برقرار نیست، ثبت قطعی خرید معلق بماند.
- HTML و پاسخ خصوصیِ سبد، حساب و سفارش در CDN عمومی cache نشوند و دادهٔ حساس `no-store` بگیرد. logout، Back و نشست دوم تست شوند. هماهنگی ابطال multi-instance و CDN در staging با آزمون از دو نمونه.
- آیکون کوچک تعاملی از SVG تأییدشده، SVGO و در صورت نیاز SVGR، با `currentColor` برای تک‌رنگ و رفتار RTL تعریف‌شده. فقط آیکون‌های واقعی import شوند. برای نام دسترس‌پذیر و icon-only button نمونه بگذار.
- لوگو و تصویرسازی ثابت می‌توانند فایل SVG بیرونی با ابعاد مشخص باشند. PNG فایل raster با ابعاد، alt و کاربرد مناسب است. برای گرافیک حجیم فرمت مناسب را آزمایش کن. asset آپلودی فروشنده در DOM به‌صورت SVG inline وارد نشود.
- `ProductImage` در domain خرید روی `next/image` با `sizes` متناسب با کارت و گالری. CDN یا بهینه‌ساز Next مالک تبدیل باشد. نسخهٔ zoom هنگام نیاز دریافت شود. LCP اولیه زود کشف شود، تصاویر زیر fold lazy باشند، و فضا قبل از دریافت رزرو شود. در تست، `currentSrc`، viewport، بایت و CLS را بررسی کن.
- Figma MCP فقط ابزار زمان توسعه است. اگر دستیار یا نمای MCP به محصول رسید، مرز کلاینتش lazy، تاریخچه و اندازهٔ داده محدود، و cleanup درخواست، stream و listener تعریف شود. خرابی و حافظهٔ retained بعد از چند بار باز/بسته‌کردن در Chromium و دستگاه هدف بررسی شود. نمای MCP Apps در iframe میزبان چرخه و تم خودش را تست می‌کند.

## ۸. mock، first slice و معیارهای داده‌ای

ربط دو اپ با HTTP mock مشترک و store آزمایشی ثابت اثبات شود. دو context مرورگر جدا برای کارمند و فروشنده بساز. fixture برای هر تست namespace جدا یا reset بین اجرا داشته باشد. mock ویژهٔ demo و تست است و fixture ساختگی مصرف می‌کند. route و header کنترل سناریو در استقرار محصول وارد نشود.

| کیس | معیار قابل مشاهده |
| --- | --- |
| ثبت اولیه | پرونده با وضعیت در انتظار ظاهر شود. کارمند همان پرونده را با فیلتر و deep link ببیند. |
| اصلاح | کارمند دلیل وارد کند. فروشنده بعد از refresh دلیل را ببیند و بتواند اصلاح و دوباره ارسال کند. |
| شکست A پیش از اعمال | mock قبل از اثر خطا دهد. نسخه و شمار تصمیم ثابت بمانند. متن حفظ شود و تلاش دوبارهٔ همان نیت فقط یک اثر داشته باشد. |
| شکست B پس از اعمال | mock اثر و نتیجهٔ شناسهٔ نیت را ثبت کند، سپس پاسخ را قطع کند. UI وضعیت نامعلوم نشان دهد. تکرار همان کلید و بدنه نتیجهٔ قبلی دهد و شمار اثر همان یک بماند. |
| رقابت و مجوز | کلید تکراری با بدنهٔ متفاوت رد شود. تکرار معتبر پیش از رد به‌خاطر version قدیمی به نتیجهٔ ذخیره‌شده برسد. تصمیم تازه با version قدیمی تعارض بدهد. فروشندهٔ دوم پروندهٔ اول را نبیند. |
| refresh و وضعیت UI | پس از بازگشت از resize یا refetch، draft محلی باقی بماند. پس از refresh، تصمیم ثبت‌شده از سرور mock خوانده شود. UI در حالت نامعلوم شناسهٔ پیگیری را برای بازیابی عملیات حفظ کند. |

آزمون مسیرهای محلی، سیاست پاسخ mock را ثابت می‌کند. آزمون staging جدا باید idempotency و authorization تولید را ثابت کند. در production تغییر وضعیت و ثبت نتیجه تابع قرارداد server و OpenAPI نهایی است. تست رکوردهای اثر را از همان محیط آزمایشی بخواند تا از اتکا به toast موفقیت فراتر برود.

## ۹. QA، diff و Monkey

| لایه | ابزار و پذیرش |
| --- | --- |
| منطق و جزء | Vitest و Testing Library. رفتار قابل مشاهده مبنای تست است. نام کلاس، markup وابسته به primitive و state خصوصی قرارداد تست قرار نگیرند. |
| Functional | Playwright برای مسیر واقعی، failure path، keyboard، تعامل دو نقش، refresh و deep link. تست SSR محتوا را در HTML اولیهٔ Next چک کند. |
| Figma-to-browser | Playwright screenshot + PNG همان node و revision + Pixelmatch/overlay. viewport، فونت، تم، fixture و pixel scale یکسان. گزارش سه‌تصویری و لینک فریم. |
| Visual regression | `toHaveScreenshot` با baseline مرورگر مصوب، ورودی ثابت و runner تصویر استاندارد. diff خودکار فقط شواهد ایجاد کند. تغییر عمدی مرجع با بازبینی مسئول طراحی. |
| Responsive QA | عرض از کم به زیاد و دوباره کم شود. پیشنهاد اولیه ۳۲۰–۱۴۴۰ CSS px با گام ۱۶ و قبل/روی/بعد از breakpointهای محصول. بازکردن مستقیم چند عرض میانی. متن بلند فارسی، focus، scroll و overflow اندازه‌گیری شوند. fixture شامل مبلغ تومان، تاریخ شمسی، SKU لاتین، شناسهٔ دارای صفر ابتدایی و مقدار واردشده با ارقام فارسی باشد. |
| دسترس‌پذیری | axe روی حالت‌های باز و خطا، بررسی صفحه‌کلید، label، ترتیب فوکوس و RTL. بررسی کیبورد واقعی فارسی، لمس و safe area در دستگاه هدف پیش از انتشار حساس. |
| Monkey هدفمند | fast-check با commandهای مجاز و Playwright روی mock. هر شکست seed، shrink path، دنبالهٔ عمل، width، شرط نقض‌شده و trace داشته باشد. |

### قرارداد Monkey

برای هر جریان، مدل کوچک عملیات و state تعریف کن. نمونه برای پرونده شامل «آزاد»، «دیالوگ باز»، «در حال ثبت»، «نتیجه نامعلوم»، «ثبت قطعی» و «تعارض» است. commandها مانند بازکردن، تایپ دلیل، resize، refetch، ثبت، retry یا refresh فقط در state مجاز اعمال شوند. رخداد قطع پاسخ یا خطای قبل از ثبت را mock تزریق کند. هر اجرای property دارای fixture تازه باشد. عمل‌های تست با role/label و انتظار وضعیت انجام شوند.

- invariantها نمونه‌ای از درستی دامنه باشند. «draft تا اقدام آگاهانه باقی می‌ماند»، «تصمیم تأییدشده دوبار اثر ندارد»، «نشست دوم دادهٔ نامجاز نمی‌بیند»، «گم‌شدن پاسخ موفقیت جعلی ایجاد نمی‌کند»، «کنترل اصلی در عرض پشتیبانی‌شده قابل دسترسی است».
- پیش‌فرض برای توسعه و MR، مجموعهٔ کوچک seedهای ثبت‌شده و تعداد اجرای محدود در config مشترک باشد. پس از پایدارشدن زمان اجرا، job شبانه بذرقابل‌ثبت بیشتری جست‌وجو کند. تعداد اجرا با زمان runner تنظیم و در گزارش درج شود.
- ترتیب شکستِ کوچک‌شده را همان نسخه و شرایط با seed و path اجرا کن. اگر مرورگر، زمان، داده یا شبکه علت nondeterminism است، اول fixture یا انتظار را پایدار کن. تست شکست‌خورده را با انتظار کلی، retry نامحدود یا تغییر خودکار baseline سبز نکن.
- فرمان بازپخش باید بر اساس مسیر تست و seed دقیق چاپ شود. نمونهٔ قرارداد `pnpm test:monkey -- --flow vendor-review --seed 81 --path 2:1:0`. پیاده‌سازی wrapper باید این گزینه‌ها را parse و به fast-check بدهد. آزمون کوچک شکست واقعی به regression ثابت تبدیل شود.
- فعالیت Monkey محدود به app محلی یا محیط تست مصوب با دادهٔ ساختگی باشد. روی درگاه، ارسال واقعی یا دادهٔ تولید اجرا نشود. تست و diff بدون مدل اجرا شوند. تحلیل ایجنت بعد از تولید شواهد انجام می‌شود.

## ۱۰. CI، فرمان‌ها و generator

| فرمان پیشنهادی root | حداقل رفتار |
| --- | --- |
| `pnpm dev:demo` و `pnpm demo:reset` | اجرای appهای دمو با HTTP mock و بازنشانی fixture. |
| `pnpm dev:design` و `pnpm docs:check` | اجرای کاتالوگ، بررسی public exports و نمونه‌های قابل بارگیری. |
| `pnpm lint`، `pnpm typecheck`، `pnpm test:unit` | checkهای مستقل با خروجی غیرصفر روی شکست. `pnpm check` همین‌ها را هماهنگ کند و drift قرارداد را در صورت تغییر بسنجد. |
| `pnpm test:e2e`، `pnpm test:visual`، `pnpm test:monkey` | حالت‌های مستقل، اجرای قابل فیلتر، گزارش JUnit یا artifact. visual دو نوع مرجع را با برچسب متفاوت منتشر کند. |
| `pnpm build` | build هدف‌های workspace براساس dependency graph. در شروع سه اپ و سپس catalog. |

CI از checkout تمیز و `--frozen-lockfile` استفاده کند. قبل از commit format و lint و تست متمرکز. قبل از merge checks مرتبط و build/test مصرف‌کنندگان مستقیم و غیرمستقیم. تغییر در ui، هر مصرف‌کنندهٔ محصول و کاتالوگ را درگیر می‌کند. تغییر panel-ui دو پنل و کاتالوگ را. برای config، فونت، theme، spec بیرون workspace و lockfile، fallback صریح بررسی کامل داشته باش. اجرای pre-commit جای کنترل merge را نمی‌گیرد. گزارش JUnit و exit code و تصاویر و trace در GitLab خصوصی. پاک‌سازی و retention متناسب با دادهٔ تست.

از بررسی Nx یک ADR قابل ارزیابی بساز. ببیند import غیرمجاز را می‌گیرد، همهٔ مصرف‌کنندگان Field را انتخاب می‌کند و نسبت به pnpm/ESLint هزینهٔ ارزشمندی دارد. بعد از رشد، استقلال انتشار کارکنان با شواهد تأخیر تیمی، ایزوله‌سازی، بررسی deep link و rollback تصمیم‌گیری شود. asset نسخهٔ قبلی برای tab باز و retry محدود بارگیری lazy route در طرح انتشار باشد.

### اسکریپت ساخت پنل

پس از دو feature پذیرفته‌شده و پوستهٔ واقعی، CLI قطعی TypeScript از همان تمپلیت استفاده کند.

```bash
pnpm new:panel employer --template dashboard --dry-run
pnpm new:staff-module finance --template review-queue --dry-run
```

- پنل مستقل Vite با `lang="fa"` و `dir="rtl"`، routes، تم، AppShell، متن و fixture نمونهٔ فارسی و smoke test جهت بسازد. ماژول staff route و navigation و feature خودش را به همان اپ اضافه کند.
- نام و مسیر اعتبارسنجی شوند. dry-run تغییر فایل و route را نشان دهد. پیش از نوشتن، برخورد با مقصد بررسی شود. اجرای تکراری روی مقصد موجود بدون overwrite فایل دست‌نویس خاتمه یابد.
- خروجی از public exportهای ui و panel-ui استفاده کند و کپی جزء مشترک نسازد. تست generator ساختار خروجی در مسیر موقت، dry-run، نام نامعتبر یا تکراری و smoke route/build را پوشش دهد.
- فرمان‌های بالا بخشی از تحویل آینده‌اند. در MR اولیه فقط فرمان‌هایی که واقعاً ثبت شده‌اند در README قابل اجرا معرفی شوند.

## ۱۱. شیوهٔ کار ایجنت و مستندات

در ریشه `AGENTS.md` کوتاه شامل ترتیب کار، مسیر نمونهٔ معتبر، چک‌های اجباری و لینک این سند. دستور تغییر را از نزدیک‌ترین scope معتبر بخوان. قراردادهای تصمیمی در `docs/adr`. مستندات UI اجراشده در کاتالوگ. برای هر تکهٔ کار، ابتدا هدف و acceptance criteria و پوشش را بنویس. بعد کوچک‌ترین تغییر کاربردی را اجرا و پیش از گسترش دامنه با شواهد validate کن.

یک درخواست خوب برای پیاده‌سازی این عناصر را دارد: نقش و هدف کاربر، app و feature مقصد، فریم و variant، endpoint و اثر مورد انتظار، خطاهای مهم و آزمون پذیرش. در یک MR رفتار، مسیر کد، مصرف‌کنندگان و خروجی تست را ثبت کن. تصمیم‌های پول، مجوز و تغییر مبنای طراحی برای مالک مربوط به بازبینی برسد. وقتی یک dependency یا فایل خارج scope لازم می‌شود دلیل را ثبت کن و تغییر نامرتبط انجام نده.

### منابع اجرایی

- [shadcn monorepo](https://ui.shadcn.com/docs/monorepo)، [CSS source در Tailwind](https://tailwindcss.com/docs/detecting-classes-in-source-files) و [سازگاری مرورگر Tailwind](https://tailwindcss.com/docs/compatibility).
- [VitePress docs MVPUikit](https://github.com/SamAbaasi/MVPUikit/blob/6a84f7c6722104d9dc3527614177307b594d2931/docs-site/README.md) و [CLI نمونهٔ MVPUikit](https://github.com/SamAbaasi/MVPUikit/blob/6a84f7c6722104d9dc3527614177307b594d2931/packages/cli/src/commands/new.ts).
- [Figma Variables](https://developers.figma.com/docs/rest-api/variables-endpoints/)، [Image export](https://developers.figma.com/docs/rest-api/file-endpoints/) و [Code Connect](https://developers.figma.com/docs/code-connect/).
- [Playwright screenshots](https://playwright.dev/docs/test-snapshots)، [fast-check model-based](https://fast-check.dev/docs/advanced/model-based-testing/)، [GitLab JUnit](https://docs.gitlab.com/ci/testing/unit_test_reports/).
- [Next self-hosting](https://nextjs.org/docs/app/guides/self-hosting)، [next/image](https://nextjs.org/docs/app/api-reference/components/image) و [قرارداد تلاش مجدد AWS](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

## ۱۲. دستور نهایی ایجنت برای هر تغییر

**هر قابلیت یا تغییر را اجرا کن، تست کن، شواهدش را بخوان، نتیجه بگیر و فقط بعد از پذیرش به قدم وابسته برو.**

۱. **پیش از تغییر، یک ماتریس کوچک بنویس.** برای هر معیار پذیرش، مسیر عادی، شکست مرتبط، اپ درگیر و نوع شاهد را مشخص کن. مورد ظاهری را به fixture فارسی، RTL و viewport، و عملیات را به نتیجهٔ داده‌ای نگاشت کن. خروجی قابل مشاهدهٔ هر تغییر را در حالت عادی و خطای مربوط برای فارسی و RTL بررسی کن. اگر تغییری فقط مستنداتی است، دلیل نامرتبط بودن functional یا Monkey را ثبت و check مستند را اجرا کن.

۲. **تست واقعی اجرا کن.** برای رفتار تازه یا اصلاح‌شده تست functional متمرکز لازم است. اگر جریان تعاملی یا state تغییر کرد، Monkey متمرکز با seed ثبت‌شده را هم اجرا کن. در تغییر بصری، screenshot و diff مربوط را ببین. در تغییر مشترک، test/build مصرف‌کنندگان را فعال کن. اگر هنوز runner Monkey ساخته نشده و این فاز به آن وابسته است، harness حداقلی روی mock همان جریان را بساز و replay را صحت‌سنجی کن.

۳. **قبل از verdict شواهد را بررسی کن.** exit code و نام تست، expected/actual، trace و تصویر، شمار اثر سمت mock و در Monkey شناسهٔ seed و path شکست را بخوان. اگر حالت B در مرورگر موفق شد ولی شمار تصمیم دو است، قابلیت رد می‌شود. اگر گزارش فقط از اجرای دیگر یا نسخهٔ قبلی است، اجرای تازه لازم است.

۴. **شکست را مستقل بازتولید و دسته‌بندی کن.** مسیر ثابت یا seed و path را روی fixture تمیز دوباره اجرا کن. مشکل را میان رفتار محصول، قرارداد تست، fixture، محیط و تغییر عمدی طراحی تشخیص بده. کمینهٔ اصلاح را اعمال کن و تست متمرکز و سپس ماتریس متاثر را تکرار کن. در صورت مشاهدهٔ flake، علت را تعیین کن. اختلاف طراحی عمدی را با شواهد به مالک طرح بده.

۵. **تصمیم بگیر و پیش برو.** وقتی معیارهای این تغییر با شواهد تازه پاس شدند، برو سراغ قدم بعدی. برای اشکال قابل‌رفع در کد، fixture یا setup خودت اصلاح و اجرا را ادامه بده. اگر تصمیم واقعی محصول، دسترسی لازم یا تغییری خارج scope مانع شد، تنها همان بخش را متوقف کن و کارهای مستقل را جلو ببر. وضعیت واقعی blocker و آخرین شاهد معتبر را گزارش کن.

۶. **یک نتیجهٔ کوتاه و بازپخش‌پذیر برای کاربر بده.** معیارها، اجرا، شکست و رفع، و گام بعدی را با وضعیت واقعی ثبت کن. برای بخش اجرا‌نشده، علت و اثر آن بر اطمینان را بنویس. تعداد run را با تعداد seed یا coverage اشتباه نگیر.

```text
Change / commit: …
Acceptance: PASS | FAIL | BLOCKED
Checks: actual command, exit code, cases and affected apps
Functional evidence: test name, expected/actual, artifact
Visual evidence: frame or browser baseline, viewport, diff
Monkey evidence: seed(s), runs, failing path or replay result
What failed and how it was fixed: …
Open evidence / decision: …
Next step taken or exact blocker: …
```
