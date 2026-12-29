# بررسی موردی noindex در مقالات تازه منتشرشده دانشنامه — 2026-12-28

## 1. هدف و وضعیت پرونده

این سند برای ثبت و پیگیری یک الگوی غیرعادی در ایندکس مقالات تازه منتشرشده دانشنامه آماگ ایجاد شده است. هدف، حفظ شواهد فعلی تا زمان شناسایی علت ریشه‌ای، اصلاح آن و ثبت نتیجه اعتبارسنجی است.

- **تاریخ شروع بررسی:** 2026-12-28
- **بخش:** دانشنامه `/wiki/`
- **دامنه:** 12 مقاله منتشرشده طی حدود شش روز؛ 8 مقاله بررسی‌شده به‌صورت نمونه
- **یافته اولیه گزارش‌شده:** 4 مقاله از 12 مقاله در GSC با دلیل `Excluded by ‘noindex’ tag` دیده شده‌اند؛ 8 مقاله دیگر طبق بررسی اولیه سالم/ایندکس‌شده بوده‌اند.
- **وضعیت پرونده:** باز؛ علت ریشه‌ای مشخص نشده؛ اصلاحی انجام نشده است.
- **اصل مهم:** این سند مشکل را ثبت می‌کند و نباید به‌عنوان اثبات وجود یک باگ مشخص در قالب، کش یا فرایند انتشار تفسیر شود.

## 2. چهار مقاله دارای سابقه noindex در GSC

| مقاله | URL | تاریخ انتشار | آخرین ویرایش ثبت‌شده | وضعیت تاریخی GSC |
|---|---|---|---|---|
| انواع اسناد ملکی؛ رسمی، عادی، تک‌برگ، مشاع و مفروز | `https://amagestate.com/wiki/property-deed-types-official-ordinary/` | 1405/10/02 10:15 | 1405/10/02 10:15 | Excluded by noindex |
| ملک در طرح دولت یا شهرداری؛ مهلت ۱۸ ماه و ۵ سال | `https://amagestate.com/wiki/property-plan-18-months-5-years/` | 1405/10/02 12:05 | 1405/10/02 12:05 | Excluded by noindex |
| مهلت اعتراض به تملک ملک | `https://amagestate.com/wiki/expropriation-appeal-deadline/` | 1405/10/02 13:30 | 1405/10/06 13:17 | Excluded by noindex |
| ثبت‌نام زمین شهری و مسکن روستایی | `https://amagestate.com/wiki/housing-land-registration-dey-1405/` | 1405/10/06 14:50 | 1405/10/06 14:50 | Excluded by noindex |

### 2.1 شواهد URL Inspection و تست زنده

در گزارش تاریخی URL Inspection برای هر چهار مقاله، وضعیت `Excluded by ‘noindex’ tag` ثبت شده بود. داده‌های ارائه‌شده در بررسی شامل موارد زیر است:

- Crawl allowed: Yes
- Page fetch: Successful
- Indexing allowed: No
- علت گزارش‌شده: `noindex` detected in robots meta tag
- User-declared canonical با URL بررسی‌شده یکسان بود.
- در نمونه‌های بررسی‌شده، Google-selected canonical برابر Inspected URL گزارش شده بود یا در وضعیت مربوط به noindex، مسئله Canonical به‌عنوان علت گزارش نشده بود.

در تست زنده GSC که در 2026-12-28 اجرا شد، هر چهار مقاله نتیجه یکسانی داشتند:

- Page can be indexed
- Crawl allowed: Yes
- Page fetch: Successful
- Indexing allowed: Yes
- متاتگ فعلی مشاهده‌شده: `<meta name="robots" content="index, follow, max-image-preview:large" />`
- User-declared canonical: همان URL
- Google-selected canonical: `Only determined after indexing`

**نتیجه:** وضعیت فعلی تست زنده با وضعیت تاریخی ثبت‌شده در GSC متفاوت است. تست زنده نشان می‌دهد هنگام اجرای تست، مانع noindex در پاسخ دریافتی Google Inspection Tool مشاهده نشده است. این نتیجه به‌تنهایی زمان یا علت تغییر وضعیت را مشخص نمی‌کند و تضمین ایندکس‌شدن نیست.

### 2.2 تاریخ آخرین خزش ثبت‌شده

| مقاله | Last crawl ثبت‌شده در GSC |
|---|---|
| انواع اسناد ملکی | 2026-12-23، ساعت 12:06:57 |
| ملک در طرح دولت یا شهرداری | 2026-12-23؛ ساعت دقیق در یادداشت فعلی ثبت نشده |
| مهلت اعتراض به تملک ملک | 2026-12-26؛ ساعت دقیق در یادداشت فعلی ثبت نشده |
| ثبت‌نام زمین شهری و مسکن روستایی | 2026-12-27؛ ساعت دقیق در یادداشت فعلی ثبت نشده |

**محدودیت:** برای سه ردیف آخر، تاریخ/ساعت دقیق باید در صورت نیاز از گزارش اصلی URL Inspection بازیابی شود. Last crawl فقط آخرین خزش ثبت‌شده را نشان می‌دهد و تاریخچه کامل خزش‌ها یا HTML دریافتی در خزش‌های قبلی را در اختیار نمی‌گذارد.

## 3. چهار مقاله سالمِ مقایسه‌ای

چهار مقاله دیگر از همان بازه انتشار برای مقایسه انتخاب شدند. طبق گزارش URL Inspection، هر چهار مقاله در وضعیت `Page is indexed` / `Submitted and indexed` قرار داشتند.

| مقاله | URL | تاریخ انتشار | آخرین ویرایش ثبت‌شده | وضعیت |
|---|---|---|---|---|
| ابطال تملک ملک | `https://amagestate.com/wiki/property-acquisition-annulment/` | 1405/10/06 10:00 | 1405/10/06 10:29 | Indexed |
| تصرف ملک پیش از پرداخت بها | `https://amagestate.com/wiki/land-possession-before-payment/` | 1405/10/03 13:20 | 1405/10/06 13:36 | Indexed |
| پلاک اصلی و فرعی | `https://amagestate.com/wiki/main-sub-plaque-vs-subdivision-lot/` | 1405/10/05 15:00 | 1405/10/05 15:00 | Indexed |
| مرجع صالح تملک اراضی | `https://amagestate.com/wiki/land-acquisition-jurisdiction/` | 1405/10/01 18:00 | 1405/10/06 13:41 | Indexed |

### 3.1 شواهد URL Inspection

برای هر چهار مقاله، وضعیت ایندکس‌شده و Canonical انتخابی گوگل مطابق URL بررسی‌شده گزارش شد. برای مقاله `property-acquisition-annulment` گزارش کامل زیر مستقیماً از GSC ارائه شد:

- Page indexing: Page is indexed
- Sitemaps: `/feed/wiki.xml`، `/sitemap-wiki-1.xml` و `/sitemap.xml`
- Referring page: None detected
- Last crawl: 2026-12-27 10:01:08
- Crawled as: Googlebot smartphone
- Crawl allowed: Yes
- Page fetch: Successful
- Indexing allowed: Yes
- User-declared canonical: همان URL
- Google-selected canonical: Inspected URL

برای چهار مقاله سالم، متاتگ robots فعلیِ ارائه‌شده در بررسی به شکل زیر بود:

`<meta name="robots" content="index, follow, max-image-preview:large" />`

**محدودیت:** گزارش کامل تست زنده با تمام فیلدها در این مرحله فقط برای نمونه بالا به‌صورت متن ثبت شده است. برای سایر سه مقاله سالم، شواهد فعلی شامل وضعیت Indexed در URL Inspection و متاتگ robots ارائه‌شده است؛ نباید جزئیات گزارش کامل آن‌ها بدون مشاهده مستقیم فرض شود.

### 3.2 تاریخ آخرین خزش ثبت‌شده

| مقاله | Last crawl ثبت‌شده |
|---|---|
| ابطال تملک ملک | 2026-12-27 10:01:08 |
| تصرف ملک پیش از پرداخت بها | 2026-12-24؛ حدود 18:12 |
| پلاک اصلی و فرعی | 2026-12-26؛ حدود 15:20 |
| مرجع صالح تملک اراضی | 2026-12-28؛ حدود 09:59 |

زمان‌های تقریبی در سه ردیف آخر مطابق خروجی بررسی قبلی ثبت شده‌اند؛ در صورت نیاز به دقت ثانیه‌ای باید از URL Inspection اصلی استخراج شوند.

## 4. مقایسه زمانی و الگوهای مشاهده‌شده

### 4.1 زمان انتشار در برابر آخرین خزش

- مقاله سالم «ابطال تملک ملک» در 1405/10/06 ساعت 10:00 منتشر شده و Last crawl ثبت‌شده آن 10:01:08 همان روز است؛ وضعیت آن Indexed است.
- مقاله مشکل‌دار «ملک در طرح دولت یا شهرداری» در 1405/10/02 ساعت 12:05 منتشر شده و در خزش ثبت‌شده بعدی، noindex گزارش شده است.
- مقاله سالم «پلاک اصلی و فرعی» در 1405/10/05 ساعت 15:00 منتشر شده و حدود 20 دقیقه بعد خزش شده؛ وضعیت آن Indexed است.
- مقاله مشکل‌دار «انواع اسناد ملکی» در 1405/10/02 ساعت 10:15 منتشر شده و در خزش ثبت‌شده همان روز noindex گزارش شده است.

این نمونه‌ها نشان می‌دهند سرعت خزش به‌تنهایی تفاوت دو گروه را توضیح نمی‌دهد. همچنین فاصله کوتاه انتشار تا خزش، به‌تنهایی اثبات‌کننده یا ردکننده مشکل نیست.

### 4.2 ویرایش محتوا

- مقاله مشکل‌دار «مهلت اعتراض به تملک ملک» در 1405/10/06 ویرایش شده، اما در داده تاریخی بررسی‌شده همچنان در گروه noindex بوده است.
- مقاله سالم «تصرف ملک پیش از پرداخت بها» نیز پس از انتشار و در 1405/10/06 ویرایش شده و ایندکس شده است.
- سایر مقالات در دو گروه نیز با ویرایش‌های متفاوت، نتایج متفاوتی دارند.

بنابراین ویرایش محتوا به‌تنهایی توضیح کافی برای تفاوت وضعیت نیست.

### 4.3 خزش مجدد

فرضیه مطرح‌شده این است که شاید برخی صفحات در خزش اول با noindex دریافت شده‌اند و در خزش بعدی وضعیت index گرفته‌اند. این فرضیه هنوز اثبات نشده است.

محدودیت مهم: URL Inspection فقط آخرین خزش ثبت‌شده را نشان می‌دهد و تاریخچه کامل خزش‌های عادی Googlebot را نمایش نمی‌دهد. تست زنده نیز یک تست مستقل است و به‌خودی‌خود تاریخچه خزش عادی یا وضعیت ایندکس را به‌روزرسانی نمی‌کند.

## 5. فرضیه‌های باز؛ نه علت‌های اثبات‌شده

با توجه به اختلاف وضعیت تاریخی و فعلی، احتمال‌های زیر برای بررسی باز می‌مانند:

1. **تغییر وضعیت خروجی پس از خزش قبلی:** ممکن است در زمان خزش ثبت‌شده، پاسخ صفحه دارای noindex بوده و در زمان تست زنده، متاتگ به index تغییر کرده باشد.
2. **رفتار متغیر در ارائه HTML:** ممکن است پاسخ صفحه در زمان‌ها یا درخواست‌های متفاوت یکسان نباشد.
3. **تفاوت پاسخ بر اساس مسیر انتشار یا وضعیت صفحه:** ممکن است مرحله‌ای از فرایند انتشار/ویرایش یا وضعیت محتوا در پنل بر خروجی robots اثر گذاشته باشد.
4. **کش یا تأخیر در به‌روزرسانی پاسخ:** احتمال اثرگذاری cache یا لایه تحویل محتوا قابل بررسی است، اما هنوز شاهد مستقیمی برای آن وجود ندارد.

هیچ‌یک از موارد بالا علت قطعی اعلام نمی‌شود.

## 6. مواردی که فعلاً علت شناخته‌شده محسوب نمی‌شوند

- **درخواست دستی ایندکس:** مسئول ثبت درخواست ایندکس کاربر است و اعلام کرده شخص دیگری این کار را انجام نمی‌دهد. در این بررسی هیچ شاهدی وجود ندارد که درخواست دستی، عامل ایجاد noindex بوده باشد.
- **Canonical:** در چهار مقاله مشکل‌دار، Canonical اعلام‌شده با URL خود صفحه یکسان بوده است؛ تست زنده نیز همین وضعیت را نشان داده است. بنابراین در داده‌های فعلی، Canonical علت گزارش‌شده عدم ایندکس نیست.
- **ممنوعیت خزش:** Crawl allowed در نمونه‌ها Yes بوده است.
- **شکست دریافت صفحه:** Page fetch موفق گزارش شده است.
- **عبارت عمومی Live Test:** پیام `URL will be indexed only if certain conditions are met` هشدار عمومی درباره تضمین‌نشدن ایندکس است و به‌تنهایی خطای noindex یا علت مشکل نیست.
- **Sitemap temporary processing error:** در برخی گزارش‌های Discovery دیده شده، اما علت اصلی اعلام‌شده برای چهار URL، noindex بوده است. این دو موضوع نباید بدون شواهد به هم مرتبط فرض شوند.

## 7. وضعیت فعلی و تصمیم‌های اجرایی

### یافته‌های تأییدشده

- 4 مورد از 12 مقاله منتشرشده طی حدود شش روز اخیر، در GSC با دلیل noindex گزارش شده‌اند.
- چهار مقاله مشکل‌دار در تست زنده 2026-12-28، `Indexing allowed: Yes` و متاتگ فعلی `index, follow` داشته‌اند.
- چهار مقاله مقایسه‌ای در وضعیت Indexed بوده‌اند.
- در نمونه کامل ارائه‌شده برای مقاله سالم «ابطال تملک ملک»، گوگل همان URL را Canonical انتخاب کرده است.
- فرایند انتشار در پنل شامل وضعیت‌های پیش‌نویس، در انتظار تأیید، زمان‌بندی، منتشرشده و بایگانی‌شده است. طبق توضیح مسئول آماگ، رفتار معمول انتشار برای مقالات تقریباً یکسان است و مدل متفاوتی برای این نمونه‌ها گزارش نشده است.

### تصمیم‌های فعلی

1. هیچ تغییر سراسری در robots، canonical یا تنظیمات انتشار صرفاً بر اساس این شواهد انجام نشود.
2. تا پیش از شناسایی علت، این پرونده باز بماند و داده‌های جدید به همین سند افزوده شود.
3. وضعیت تاریخی GSC از وضعیت فعلی Live Test جدا ثبت شود؛ این دو نباید در یک ستون یا یک مفهوم ادغام شوند.
4. هیچ‌یک از فرضیه‌های کش، قالب یا فرایند انتشار به‌عنوان علت قطعی اعلام نشود.
5. درخواست ایندکس انبوه یا تغییرات گسترده بدون تشخیص علت انجام نشود.

## 8. برنامه ادامه بررسی

1. برای مقاله بعدی که منتشر می‌شود، بلافاصله پس از انتشار Live Test در GSC اجرا و نتیجه کامل آن ثبت شود.
2. در صورت امکان، همان URL در فاصله‌های زمانی بعدی دوباره بررسی شود تا مشخص شود آیا وضعیت robots در پاسخ زنده ثابت می‌ماند.
3. برای هر نمونه جدید، تاریخ/ساعت انتشار، ویرایش، اولین مشاهده در GSC، Last crawl و نتیجه Live Test در یک جدول ثبت شود.
4. در صورت تکرار مشکل، نمونه جدید با چهار مقاله سالم و چهار مقاله مشکل‌دار فعلی مقایسه شود.
5. پس از شناسایی علت، اصلاح محدود و قابل بازگشت انجام و با Live Test و خزش/ایندکس بعدی اعتبارسنجی شود.
6. پس از اثبات اصلاح، همین سند با علت ریشه‌ای، دامنه اثر، اقدام اصلاحی، تاریخ اجرا و شواهد پس از اصلاح به‌روزرسانی شود.

## 9. وضعیت نهایی در زمان ثبت

**وضعیت: Open — Investigation in progress**

علت ریشه‌ای هنوز مشخص نیست. شواهد فعلی یک اختلاف بین وضعیت تاریخی ثبت‌شده توسط GSC و وضعیت فعلی در Live Test را نشان می‌دهند. گام بعدی، ثبت کنترل‌شده وضعیت مقاله در لحظه انتشار و پیگیری تغییرات همان URL است؛ نه اعمال تغییرات گسترده بر کل سایت.


## 10. آزمایش کنترل‌شده مقاله تازه «فرم ج» — 2026-12-29

برای مشاهده رفتار انتشار، کشف و خزش یک URL تازه، مقاله زیر به‌عنوان نمونه جدید بررسی شد:

- **عنوان:** فرم ج چیست؟ معنی فرم ج سبز و قرمز و راه اعتراض اداری و قضایی
- **URL:** `https://amagestate.com/wiki/form-jim-housing-appeal/`
- **زمان انتشار اعلام‌شده در پنل:** 1405/10/08 ساعت 10:35
- **pubDate در RSS:** `Tue, 29 Dec 2026 10:38:07 +0330`

### 10.1 توالی مشاهدات

| زمان | منبع/آزمایش | نتیجه |
|---|---|---|
| بلافاصله پس از انتشار | Open SEO Crawler با User-Agent انتخابی Googlebot Smartphone | Status 200؛ Canonical self؛ Indexable: yes. ابزار در گزارش مورد استفاده، Meta Robots و Response Headers کامل را نمایش نداد. |
| حدود 10:41 | GSC URL Inspection معمولی | URL is not on Google؛ URL unknown to Google؛ Last crawl: N/A؛ Sitemaps: No referring sitemaps detected. |
| 10:41:47 | GSC Test Live URL | URL is available to Google؛ Page can be indexed؛ Crawl allowed: Yes؛ Page fetch: Successful؛ Indexing allowed: Yes؛ User-declared canonical همان URL. عامل تست: Google Inspection Tool smartphone. |
| حدود 10:44 | بررسی RSS | URL و عنوان مقاله در `https://amagestate.com/feed/wiki.xml` وجود داشتند؛ pubDate برابر 10:38:07 +0330 بود. |
| حدود 10:53 | GSC URL Inspection مجدد | همچنان URL unknown to Google؛ Last crawl: N/A؛ Sitemaps: No referring sitemaps detected. |
| حدود 10:53 | بررسی `sitemap-wiki-1.xml` | URL مقاله در فایل پیدا نشد. |
| حدود 10:54 | بررسی پاسخ سایت با curl | درخواست با User-Agent شبیه‌سازی‌شده Googlebot Smartphone و درخواست با User-Agent مرورگر عادی، هر دو HTTP 200 و دارای Meta Robots برابر `index, follow, max-image-preview:large` و Canonical self بودند. ETag هر دو برابر `W/"ETRXzyRNQc"` و Cache-Control هر دو برابر `s-maxage=300, stale-while-revalidate` بود. هدر X-Robots-Tag در خروجی مشاهده نشد. |
| حدود 10:55 | درخواست با Cache-Control: no-cache | HTTP 200؛ همان ETag و Cache-Control در پاسخ. این درخواست به‌تنهایی منشأ پاسخ از کش یا مبدأ را مشخص نمی‌کند. |
| حدود 10:56 | درخواست شرطی با If-None-Match | HTTP 304 Not Modified؛ همان ETag؛ پاسخ Cache-Control برابر `public, max-age=300, s-maxage=300`. این نتیجه فقط اعتبار ETag را نشان می‌دهد و به‌تنهایی علت یا رفتار کش در خزش گوگل را اثبات نمی‌کند. |
| 11:48:32 | GSC URL Inspection پس از خزش عادی | Page is indexed؛ Crawled as Googlebot smartphone؛ Crawl allowed: Yes؛ Page fetch: Successful؛ Indexing allowed: Yes؛ User-declared canonical و Google-selected canonical هر دو همان URL. |

### 10.2 نتیجه نهایی نمونه تازه

در گزارش نهایی GSC:

- **Page indexing:** Page is indexed
- **Last crawl:** Dec 29, 2026, 11:48:32 AM
- **Crawled as:** Googlebot smartphone
- **Crawl allowed:** Yes
- **Page fetch:** Successful
- **Indexing allowed:** Yes
- **User-declared canonical:** Inspected URL
- **Google-selected canonical:** Inspected URL
- **Discovery → Sitemaps:** Temporary processing error
- **Discovery → Referring page:** None detected

این گزارش ثابت می‌کند Googlebot عادی صفحه را خزش کرده و صفحه ایندکس شده است. تست لایو ساعت 10:41 را نباید با خزش عادی اشتباه گرفت؛ آن تست با Google Inspection Tool smartphone انجام شده بود.

### 10.3 یافته‌های مربوط به RSS و Sitemap

- مقاله در RSS دانشنامه در زمان بررسی وجود داشت.
- مقاله در `sitemap-wiki-1.xml` در بررسی حدود ساعت 10:53 پیدا نشد.
- با این حال، تا ساعت 11:48:32 گوگل آن را خزش و ایندکس کرده بود.
- بنابراین، در این نمونه حضور URL در فایل `sitemap-wiki-1.xml` برای کشف و ایندکس‌شدن ضروری نبوده است؛ مسیر دقیق کشف URL از این گزارش مشخص نمی‌شود.
- عبارت `Temporary processing error` در بخش Discovery مربوط به اطلاعات Sitemap است و مانع ایندکس‌شدن این صفحه نشده است.
- `Referring page: None detected` به معنی اثبات نبود لینک داخلی یا خارجی نیست؛ فقط صفحه ارجاع‌دهنده‌ای در این گزارش شناسایی نشده است.

### 10.4 مقایسه پاسخ‌های HTTP

درخواست عادی و درخواست با User-Agent شبیه‌سازی‌شده Googlebot Smartphone، از نظر داده‌های استخراج‌شده یکسان بودند:

- HTTP 200
- Meta Robots: `index, follow, max-image-preview:large`
- Canonical: self-referencing
- ETag: `W/"ETRXzyRNQc"`
- Cache-Control: `s-maxage=300, stale-while-revalidate`
- X-Robots-Tag: در خروجی مشاهده نشد.

درخواست دارای `If-None-Match` پاسخ 304 و همان ETag را برگرداند. این آزمایش‌ها رفتار فعلی پاسخ به درخواست‌های ارسال‌شده از سیستم کاربر را توصیف می‌کنند؛ User-Agent جعلی، IP واقعی Googlebot نیست و این آزمایش‌ها پاسخ دریافتی Googlebot واقعی در خزش‌های گذشته را اثبات نمی‌کنند.

### 10.5 محدودیت استنتاج و اثر بر فرضیه‌ها

1. مقاله تازه با وجود غیبت در `sitemap-wiki-1.xml` در زمان بررسی، بعداً توسط Googlebot smartphone خزش و ایندکس شد. پس نبودن در این Sitemap به‌تنهایی مانع ایندکس نیست.
2. RSS مقاله را در خود داشت؛ اما شواهد فعلی نشان نمی‌دهند گوگل دقیقاً از RSS آن را کشف کرده است.
3. GSC در گزارش نهایی، `Temporary processing error` برای Sitemaps نشان داد؛ این خطا در این نمونه مانع خزش و ایندکس نشد.
4. پاسخ فعلی سایت در درخواست‌های آزمایش‌شده دارای index و Canonical صحیح بود. این موضوع احتمال تفاوت پاسخ بر اساس دو User-Agent آزمایش‌شده را در همان زمان کاهش می‌دهد، اما رفتار تاریخی یا پاسخ به IP واقعی Googlebot را رد نمی‌کند.
5. فاصله زمانی انتشار تا Last crawl عادی حدود 1 ساعت و 13 دقیقه بود. این فقط یک مشاهده برای یک URL است و نباید به‌عنوان SLA یا سرعت معمول خزش آماگ تعمیم داده شود.
6. قطع برق و وقفه ارتباط کاربر با اینترنت تقریباً هم‌زمان با فاصله انتظار برای خزش بوده است؛ هیچ شاهدی وجود ندارد که این قطعی علت خزش یا ایندکس‌شدن بوده باشد.

**وضعیت این نمونه:** Indexed؛ خزش عادی موفق در 2026-12-29 ساعت 11:48:32.

**اثر بر پرونده اصلی:** این آزمایش یک نمونه سالم از انتشار تا خزش و ایندکس را مستند می‌کند، اما علت تاریخی noindex در چهار مقاله قبلی را مشخص نمی‌کند. پرونده اصلی همچنان باز است.


## 11. ثبت جزئیات اجرایی و خروجی‌های ترمینال آزمایش 2026-12-29

این بخش برای حفظ جزئیات اجرای آزمایش اضافه شده است. هدف فقط ثبت نتیجه نهایی نیست؛ دستورهای اجراشده، مقادیر ورودی، خروجی خام مهم و محدودیت هر آزمایش نیز باید قابل بازیابی باشند.

### 11.1 بررسی حضور مقاله تازه در RSS

مقاله در خروجی فید `https://amagestate.com/feed/wiki.xml` به شکل زیر مشاهده شد:

```xml
<item>
<title>فرم ج چیست؟ معنی فرم ج سبز و قرمز و راه اعتراض اداری و قضایی</title>
<link>https://amagestate.com/wiki/form-jim-housing-appeal/</link>
<guid>https://amagestate.com/wiki/form-jim-housing-appeal/</guid>
<pubDate>Tue, 29 Dec 2026 10:38:07 +0330</pubDate>
```

این خروجی نشان می‌دهد در زمان مشاهده، عنوان، URL، GUID و pubDate مقاله در RSS حضور داشته‌اند. زمان pubDate حدود سه دقیقه پس از زمان انتشار اعلام‌شده در پنل (10:35) است.

### 11.2 دستور بررسی Sitemap اصلی مقاله تازه

دستور اجراشده برای دریافت فایل و جست‌وجوی URL:

```bash
curl -fsSL "https://amagestate.com/sitemap-wiki-1.xml" -o wiki-sitemap.xml
grep -F "form-jim-housing-appeal" wiki-sitemap.xml
```

در بررسی حدود ساعت 10:53، URL مقاله در فایل دریافت‌شده پیدا نشد. این نتیجه مربوط به همان snapshot دریافت‌شده در آن زمان است؛ برای دانستن وضعیت فعلی Sitemap باید فایل دوباره از سرور دریافت شود. فایل محلی قدیمی `wiki-sitemap.xml` به‌تنهایی وضعیت فعلی Sitemap را نشان نمی‌دهد.

### 11.3 دستور بررسی چهار مقاله دارای سابقه noindex در Sitemap

دستور اجراشده:

```bash
URLS=(
"property-deed-types-official-ordinary"
"property-plan-18-months-5-years"
"expropriation-appeal-deadline"
"housing-land-registration-dey-1405"
)

curl -fsSL "https://amagestate.com/sitemap-wiki-1.xml" -o wiki-sitemap.xml

for slug in "${URLS[@]}"; do
  if grep -Fq "$slug" wiki-sitemap.xml; then
    echo "FOUND: $slug"
  else
    echo "NOT FOUND: $slug"
  fi
done
```

خروجی واقعی ترمینال:

```text
FOUND: property-deed-types-official-ordinary
FOUND: property-plan-18-months-5-years
FOUND: expropriation-appeal-deadline
FOUND: housing-land-registration-dey-1405
```

**نتیجه:** هر چهار URL دارای سابقه noindex در snapshot دریافت‌شده از `sitemap-wiki-1.xml` حضور داشته‌اند. این یافته، فرضیه «غیبت هر چهار مقاله از Sitemap» را رد می‌کند؛ اما به‌تنهایی ثابت نمی‌کند که در زمان خزش تاریخی Googlebot نیز در Sitemap بوده‌اند یا گوگل Sitemap را در آن زمان پردازش کرده است.

### 11.4 دستورهای مقایسه پاسخ Googlebot شبیه‌سازی‌شده و مرورگر عادی

دو درخواست اجرا شد؛ یکی با User-Agent شبیه‌سازی‌شده Googlebot smartphone و دیگری با User-Agent مرورگر دسکتاپ:

```bash
URL="https://amagestate.com/wiki/form-jim-housing-appeal/"

curl -sS -A "Mozilla/5.0 (Linux; Android 10; Pixel 3 XL) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" -D googlebot-headers.txt -o googlebot.html "$URL"

curl -sS -A "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36" -D browser-headers.txt -o browser.html "$URL"
```

دستور استخراج هدرهای مهم، Meta Robots و Canonical:

```bash
echo "=== GOOGLEBOT ==="
grep -Ei 'HTTP/|cache-control|x-robots-tag|content-type|age|etag' googlebot-headers.txt
grep -Eio '<meta[^>]+name=["'\'']robots["'\''][^>]*>|<link[^>]+canonical[^>]*>' googlebot.html

echo "=== BROWSER ==="
grep -Ei 'HTTP/|cache-control|x-robots-tag|content-type|age|etag' browser-headers.txt
grep -Eio '<meta[^>]+name=["'\'']robots["'\''][^>]*>|<link[^>]+canonical[^>]*>' browser.html
```

خروجی واقعی مهم:

```text
=== GOOGLEBOT ===
HTTP/2 200
content-type: text/html;charset=utf-8
etag: W/"ETRXzyRNQc"
cache-control: s-maxage=300, stale-while-revalidate
<meta name="robots" content="index, follow, max-image-preview:large">
<link rel="canonical" href="https://amagestate.com/wiki/form-jim-housing-appeal/">

=== BROWSER ===
HTTP/2 200
content-type: text/html;charset=utf-8
etag: W/"ETRXzyRNQc"
cache-control: s-maxage=300, stale-while-revalidate
<meta name="robots" content="index, follow, max-image-preview:large">
<link rel="canonical" href="https://amagestate.com/wiki/form-jim-housing-appeal/">
```

در خروجی کامل، هر دو پاسخ همچنین `strict-transport-security` و `x-content-type-options: nosniff` داشتند. کوکی `amag_client_id` در هر درخواست مقدار جداگانه داشت. هدر `X-Robots-Tag` در خروجی فیلترشده مشاهده نشد.

**محدودیت:** این درخواست‌ها از سیستم کاربر ارسال شده‌اند. User-Agent فقط جعل شده و IP درخواست، IP تأییدشده Googlebot نیست. بنابراین این آزمایش مقایسه رفتار فعلی سایت در برابر دو User-Agent را نشان می‌دهد، نه پاسخ تاریخی یا پاسخ Googlebot واقعی.

### 11.5 درخواست Cache-Control: no-cache

دستور اجراشده:

```bash
curl -sS -A "Mozilla/5.0 (Linux; Android 10; Pixel 3 XL) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" \
-D cache-headers.txt -o /dev/null \
-H "Cache-Control: no-cache" \
"https://amagestate.com/wiki/form-jim-housing-appeal/"

grep -Ei 'HTTP/|cache-control|age:|etag|x-cache|via|date:' cache-headers.txt
```

خروجی واقعی:

```text
HTTP/2 200
date: Tue, 29 Dec 2026 07:20:22 GMT
etag: W/"ETRXzyRNQc"
cache-control: s-maxage=300, stale-while-revalidate
```

این درخواست با همان ETag و Cache-Control پاسخ گرفت. وجود `Cache-Control: no-cache` در درخواست، الزاماً به معنی تغییر هدر Cache-Control پاسخ نیست. در خروجی، `Age`، `X-Cache` و `Via` مشاهده نشدند؛ نبود این هدرها به‌تنهایی ثابت نمی‌کند پاسخ از کش عبور نکرده است.

### 11.6 درخواست شرطی If-None-Match

دستور اجراشده:

```bash
curl -sS -A "Mozilla/5.0 (Linux; Android 10; Pixel 3 XL) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" \
-D etag-headers.txt -o /dev/null \
-H 'If-None-Match: W/"ETRXzyRNQc"' \
"https://amagestate.com/wiki/form-jim-housing-appeal/"

grep -Ei 'HTTP/|date:|etag|cache-control|age:|x-cache|via' etag-headers.txt
```

خروجی واقعی:

```text
HTTP/2 304
date: Tue, 29 Dec 2026 07:20:53 GMT
etag: W/"ETRXzyRNQc"
cache-control: public, max-age=300, s-maxage=300
```

**تفسیر محدود:** سرور ETag ارسالی را معتبر دانسته و پاسخ 304 Not Modified داده است. تفاوت مقدار Cache-Control بین پاسخ 200 و 304 ثبت می‌شود، اما به‌تنهایی نشانه خطا یا اثبات ارائه نسخه stale نیست. پاسخ 304 بدنه HTML ندارد و از آن نمی‌توان Meta Robots را استخراج کرد.

### 11.7 تفکیک ساعت محلی و ساعت هدر HTTP

در گزارش GSC، زمان خزش عادی به‌صورت `Dec 29, 2026, 11:48:32 AM` نمایش داده شد. در خروجی curl، هدر Date برابر `Tue, 29 Dec 2026 07:20:22 GMT` و در درخواست شرطی `07:20:53 GMT` بود. این زمان‌ها در قالب‌های زمانی متفاوت گزارش شده‌اند و نباید بدون تبدیل منطقه زمانی با یکدیگر مقایسه شوند.

### 11.8 نتیجه‌ای که این مجموعه آزمایش‌ها مجاز می‌کند

- چهار URL قدیمی دارای سابقه noindex در Sitemap اصلیِ دریافت‌شده وجود داشتند.
- URL مقاله تازه در RSS وجود داشت و در snapshot اولیه Sitemap اصلی پیدا نشد.
- مقاله تازه، با وجود پیدا نشدن در Sitemap در آن snapshot، بعداً توسط Googlebot smartphone خزش و ایندکس شد.
- در درخواست‌های HTTP انجام‌شده از سیستم کاربر، پاسخ Googlebot شبیه‌سازی‌شده و مرورگر عادی از نظر Status، ETag، Cache-Control، Meta Robots و Canonical یکسان بود.
- سرور به درخواست شرطی با ETag پاسخ 304 داد.
- هیچ‌یک از این موارد علت ریشه‌ای noindex تاریخی چهار مقاله قدیمی را تعیین نمی‌کند.

این بخش، ثبت جزئیات آزمایش انجام‌شده است و جایگزین گزارش اصلی یا نتیجه‌گیری‌های محتاطانه بخش‌های قبل نیست.
