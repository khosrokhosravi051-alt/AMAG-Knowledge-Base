# Google Search Console — Pages (Page indexing)
## خط مبنای اولیه وضعیت ایندکس صفحات آماگ

- **تاریخ دریافت داده‌ها:** 2026-12-08
- **Property:** `https://amagestate.com/`
- **دامنه:** `amagestate.com`
- **Last update گزارش:** 2026-12-04
- **منبع:** Google Search Console؛ گزارش Pages > Page indexing
- **وضعیت:** Snapshot اولیه؛ اعداد تاریخی و ثابت، نه گزارش زنده.

> این سند وضعیت مشاهده‌شده در زمان استخراج را ثبت می‌کند. قرارگرفتن URL در دسته Not indexed لزوماً به معنی خطای فنی یا نیاز به ایندکس‌شدن آن نیست؛ عمدی‌بودن حذف، نوع صفحه، canonical و هدف محصول باید بررسی شود.

---

## 1. نمای کلی

| شاخص | مقدار نمایش‌داده‌شده |
|---|---:|
| Indexed | 551K |
| Not indexed | 1.54M |
| مجموع دلایل Not indexed در جدول | 1,536,818 |
| تعداد ردیف‌های دلایل Not indexed | 13 |
| موارد بخش Improve page appearance | 1 |

مجموع Indexed و Not indexed در Overview پیشین برابر 2,088,150 گزارش شده بود. عدد Indexed در رابط Pages به‌صورت گرد‌شده (551K) ارائه شده است.

---

## 2. دلایل Not indexed

| Reason | Source | Validation | Pages |
|---|---|---|---:|
| Page with redirect | Website | Failed | 480,974 |
| Not found (404) | Website | Failed | 420,978 |
| Excluded by ‘noindex’ tag | Website | Failed | 207,430 |
| Alternate page with proper canonical tag | Website | Failed | 102,318 |
| Server error (5xx) | Website | Failed | 42,183 |
| Duplicate without user-selected canonical | Website | Failed | 15 |
| Duplicate, Google chose different canonical than user | Google systems | Failed | 138,444 |
| Crawled - currently not indexed | Google systems | Failed | 75,875 |
| Redirect error | Website | Not Started | 1 |
| Soft 404 | Website | Started | 5,435 |
| Blocked due to access forbidden (403) | Website | Started | 4 |
| Blocked due to other 4xx issue | Website | Started | 2 |
| Discovered - currently not indexed | Google systems | Passed | 63,159 |
| **جمع** |  |  | **1,536,818** |

### سهم تقریبی دلایل بزرگ‌تر

| Reason | Pages | سهم از Not indexed |
|---|---:|---:|
| Page with redirect | 480,974 | 31.3% |
| Not found (404) | 420,978 | 27.4% |
| Excluded by ‘noindex’ tag | 207,430 | 13.5% |
| Duplicate, Google chose different canonical than user | 138,444 | 9.0% |
| Alternate page with proper canonical tag | 102,318 | 6.7% |
| Crawled - currently not indexed | 75,875 | 4.9% |
| Discovered - currently not indexed | 63,159 | 4.1% |
| Server error (5xx) | 42,183 | 2.7% |

درصدها بر اساس مجموع 1,536,818 محاسبه و تا یک رقم اعشار گرد شده‌اند.

---

## 3. Improve page appearance

این بخش جدا از Not indexed است. گوگل یک مورد را گزارش کرده است:

| Reason | Source | Validation | Pages |
|---|---|---|---:|
| Page indexed without content | Website | Started | 1 |

این URL در دسته صفحات ایندکس‌شده قرار دارد و نباید به مجموع Not indexed اضافه شود.

---

## 4. برداشت اولیه و محدودیت تفسیر

- Page with redirect و Not found (404) در مجموع 901,952 URL، حدود 58.7% از کل Not indexed را تشکیل می‌دهند. این تعداد بزرگ است، اما بدون بررسی مقصد Redirectها و علت 404ها نمی‌توان آن را معادل خطای سئو دانست.
- 207,430 URL با دستور noindex مستثنا شده‌اند. عمدی‌بودن این وضعیت و انطباق آن با سیاست ایندکس هر نوع صفحه هنوز بررسی نشده است.
- 138,444 URL در دسته Duplicate, Google chose different canonical than user قرار دارند. باید نمونه‌ها با canonical اعلام‌شده در HTML و canonical انتخابی گوگل بررسی شوند.
- 102,318 URL در دسته Alternate page with proper canonical tag قرار دارند. این وضعیت در بسیاری از پیاده‌سازی‌ها طبیعی است و به‌تنهایی خطا نیست.
- 75,875 URL در وضعیت Crawled - currently not indexed و 63,159 URL در وضعیت Discovered - currently not indexed هستند. اولی به معنی انجام خزش بدون ایندکس و دومی به معنی کشف URL بدون خزش ثبت‌شده است؛ این دو وضعیت نباید یکی تلقی شوند.
- 42,183 URL در Server error (5xx) گزارش شده‌اند و نیازمند بررسی نمونه‌ها، زمان رخداد و تکرارپذیری هستند.
- Validation وضعیت اعتبارسنجی دسته مشکل را نشان می‌دهد، نه وضعیت تک‌تک URLها. برای مثال Passed در ردیف Discovered به معنی ایندکس‌شدن URLها نیست.
- عنوان Source نشان می‌دهد گزارش، منشأ تشخیص را Website یا Google systems ثبت کرده است؛ این برچسب به‌تنهایی شدت یا عمدی‌بودن وضعیت را مشخص نمی‌کند.

---

## 5. موارد نیازمند بررسی عملی

| اولویت بررسی | دسته | تعداد | پرسش اصلی |
|---|---|---:|---|
| بالا | Page with redirect | 480,974 | آیا Redirectها عمدی، مستقیم و به مقصد مرتبط هستند؟ |
| بالا | Not found (404) | 420,978 | چه سهمی از 404ها حذف عمدی و چه سهمی لینک/URL خراب است؟ |
| بالا | Excluded by noindex | 207,430 | کدام نوع صفحات عمداً Noindex شده‌اند و آیا سیاست با هدف سئو سازگار است؟ |
| بالا | Google chose different canonical | 138,444 | گوگل چه canonicalای انتخاب کرده و چرا با انتخاب سایت متفاوت است؟ |
| بالا | Server error (5xx) | 42,183 | خطاها روی چه مسیرهایی رخ داده و آیا هنوز تکرار می‌شوند؟ |
| متوسط | Alternate with proper canonical | 102,318 | آیا canonicalها به URL درست و قابل ایندکس اشاره می‌کنند؟ |
| متوسط | Crawled - currently not indexed | 75,875 | کیفیت، محتوای تکراری، ارزش مستقل و سیگنال‌های داخلی URLها چیست؟ |
| متوسط | Discovered - currently not indexed | 63,159 | چه مسیرهایی کشف شده‌اند و چرا هنوز خزش نشده‌اند؟ |
| پایین‌تر | Soft 404 و سایر 4xx | 5,442 | آیا پاسخ و محتوای صفحه با کد وضعیت هم‌خوان است؟ |

این جدول اولویت بررسی است، نه اعلام وجود خطای تأییدشده.

---

## 6. ارتباط با بررسی Sitemap و URL Inspection

در بررسی Sitemap با تاریخ 2026-12-08، فایل `sitemap-expert-6.xml` دارای 50,000 URL کشف‌شده بود. گزارش Page indexing منتسب به این Sitemap، در Snapshot با Last update برابر 2026-12-04، شامل 13,712 مورد Discovered - currently not indexed بود. این عدد مربوط به همان گزارش منتسب به Sitemap است و نباید با کل 63,159 مورد Discovered در سطح سایت اشتباه شود.

برای یک URL نمونه از مسیر `/account/{id}/`، گزارش ذخیره‌شده URL Inspection وضعیت URL is unknown to Google را نشان داد؛ اما Live Test در 2026-12-08 نتیجه‌های زیر را ثبت کرد:
- URL is available to Google
- Crawl allowed: Yes
- Page fetch: Successful
- Indexing allowed: Yes
- User-declared canonical: همان URL
- Google-selected canonical: Only determined after indexing

HTML ذخیره‌شده همان صفحه نیز `meta robots index, follow` و canonical خودارجاع داشت. این شواهد فقط وضعیت همان URL در زمان تست را توصیف می‌کنند و برای تعمیم به کل مسیر `/account/` یا تمام URLهای noindex کافی نیستند.

---

## 7. پرسش‌های باز و اقدامات بعدی

1. بررسی نمونه URLهای Page with redirect و دسته‌بندی مسیرها و مقصدها.
2. بررسی نمونه URLهای Not found (404) و تفکیک حذف عمدی از خطای ناخواسته.
3. دریافت سیاست رسمی دولوپر درباره Noindex در مسیرهای `/account/{id}/` و سایر انواع صفحه.
4. پرس‌وجو درباره تغییرات احتمالی گذشته در robots.txt، هدر `X-Robots-Tag`، متاتگ robots و ابزار Removals.
5. بررسی نمونه‌های Google chose different canonical و تطبیق با canonical اعلام‌شده.
6. بررسی نمونه‌های Server error (5xx) و زمان آخرین خزش.
7. بررسی وضعیت Crawled و Discovered برای مسیرهای مختلف، نه صرفاً ۱۰ نمونه اول.

**وضعیت سند:** خط مبنای اولیه Pages ثبت شد. ممیزی دسته‌ها و تشخیص مشکلات واقعی پس از بررسی نمونه URLها انجام می‌شود.


## 8. بررسی نمونه‌های Page with redirect — 2026-12-08

برای تشخیص ماهیت 480,974 URL ثبت‌شده در این دسته، سه نمونه از فهرست Examples در GSC بررسی شد. هر سه URL مبدأ در گزارش URL Inspection با وضعیت `Page with redirect` نمایش داده شدند.

### نمونه اول: مسیر Account و اختلاف اسلش

**URL مبدأ:**
`https://amagestate.com/account/01KE3WMM44JP51M6RSFWGHSTSX`

- وضعیت: URL is not on Google؛ Page with redirect
- Last crawl: 2026-12-06 07:18:25
- Crawl allowed: Yes؛ Page fetch: Successful؛ Indexing allowed: Yes
- User-declared canonical و Google-selected canonical: نسخه دارای اسلش انتهایی
- Referring page: نسخه دارای اسلش انتهایی
- بخش Sitemaps: Temporary processing error

**URL مقصد/نسخه دارای اسلش:**
`https://amagestate.com/account/01KE3WMM44JP51M6RSFWGHSTSX/`

- وضعیت: URL is on Google؛ Page is indexed
- در Sitemapهای `sitemap-expert-1.xml` و `sitemap.xml` گزارش شده است.
- خزش موفق و اجازه خزش و ایندکس برقرار بوده است.
- HTTPS، Breadcrumbs و Profile page گزارش شده‌اند.

**برداشت:** این نمونه با یکسان‌سازی نسخه بدون اسلش به نسخه دارای اسلش سازگار است. نسخه مقصد ایندکس شده است؛ بنابراین Not indexed بودن URL مبدأ در این مورد به‌خودی‌خود نشانه ازدست‌رفتن صفحه نیست.

### نمونه دوم: مسیر Legal و اختلاف اسلش

**URL مبدأ:**
`https://amagestate.com/legal/property-area-shortage-claim-ruling`

- وضعیت: URL is not on Google؛ Page with redirect
- Last crawl: 2026-12-06 07:12:52
- Crawl allowed: Yes؛ Page fetch: Successful؛ Indexing allowed: Yes
- User-declared canonical و Google-selected canonical: نسخه دارای اسلش انتهایی
- Referring page: نسخه دارای اسلش انتهایی
- بخش Sitemaps: Temporary processing error

**URL مقصد/نسخه دارای اسلش:**
`https://amagestate.com/legal/property-area-shortage-claim-ruling/`

- وضعیت: URL is on Google؛ Page is indexed
- HTTPS و یک Breadcrumb معتبر گزارش شده‌اند.

**برداشت:** این نمونه نیز با یکسان‌سازی اسلش انتهایی سازگار است و مقصد آن ایندکس شده است.

### نمونه سوم: انتقال URL فارسی قدیمی به مسیر Wiki

**URL مبدأ:**
`https://amagestate.com/ماه-گرفتگی-و-ماه-خونین/`

- وضعیت: URL is not on Google؛ Page with redirect
- Last crawl: 2026-12-06 11:49:00
- Crawl allowed: Yes؛ Page fetch: Successful؛ Indexing allowed: Yes
- User-declared canonical و Google-selected canonical:
  `https://amagestate.com/wiki/blood-moon-lunar-eclipse-explained/`
- Referring pages:
  - `/wiki/blood-moon-lunar-eclipse-explained/`
  - `/post/blood-moon-lunar-eclipse-explained`
  - `/daneshname/`
- بخش Sitemaps: Temporary processing error

**URL مقصد:**
`https://amagestate.com/wiki/blood-moon-lunar-eclipse-explained/`

- وضعیت: URL is on Google؛ Page is indexed
- HTTPS، یک Breadcrumb معتبر و دو Image Metadata معتبر گزارش شده‌اند.

**برداشت:** این نمونه با انتقال یک URL قدیمی یا جایگزین به نسخه مقاله در مسیر `/wiki/` سازگار است؛ بنابراین همه موارد Page with redirect ناشی از اختلاف اسلش نیستند.

### جمع‌بندی نمونه‌ها و محدودیت نتیجه‌گیری

| نمونه | الگوی مشاهده‌شده | وضعیت مقصد |
|---|---|---|
| Account | نسخه بدون اسلش به نسخه دارای اسلش | Indexed |
| Legal | نسخه بدون اسلش به نسخه دارای اسلش | Indexed |
| URL فارسی | URL قدیمی به نسخه مقاله در `/wiki/` | Indexed |

- در هر سه نمونه، URL مبدأ در دسته Page with redirect قرار داشته و URL مقصد بررسی‌شده ایندکس بوده است.
- دو نمونه نخست با یکسان‌سازی اسلش انتهایی سازگارند؛ نمونه سوم انتقال بین ساختارهای محتوایی را نشان می‌دهد.
- این سه نمونه برای تعیین سهم هر الگو در کل 480,974 URL کافی نیستند و نباید به کل گزارش تعمیم داده شوند.
- عبارت `Temporary processing error` در بخش Sitemaps برای URLهای مبدأ مشاهده شد؛ با این داده محدود نمی‌توان آن را خطای پایدار Sitemap یا علت ریدایرکت دانست.
- URL Inspection در داده‌های ارسالی کد وضعیت HTTP (301 یا 302) و زنجیره احتمالی ریدایرکت را مشخص نکرده است؛ نوع کد هنوز تأیید نشده است.
- ایندکس بودن مقصد، سالم بودن محتوای مقصد از نظر کیفیت یا حفظ کامل رتبه و ترافیک را به‌تنهایی اثبات نمی‌کند.

### تصمیم و اقدام بعدی

1. در حال حاضر ریدایرکت‌های مشاهده‌شده حذف نشوند. نسخه اصلی دارای اسلش یا URL مقصد معتبر باید حفظ شود و لینک‌های داخلی و Sitemapها به نسخه اصلی اشاره کنند.
2. کاهش عدد Page with redirect به‌تنهایی هدف سئو نیست؛ اولویت با شناسایی ریدایرکت‌های اشتباه، مقصدهای نامرتبط، زنجیره‌ها و حلقه‌هاست.
3. برای تعیین الگوی غالب، نمونه‌های بیشتری از مسیرهای دیگر و URLهای مبدأ با مقصدهای متفاوت بررسی شود.
4. در صورت امکان، برای نمونه‌های منتخب کد HTTP و مقصد نهایی از دولوپر یا ابزار بررسی پاسخ سرور تأیید شود.

**وضعیت بررسی:** سه نمونه بررسی شده؛ هر سه مقصد ایندکس‌شده‌اند. نتیجه فعلی صرفاً نمونه‌ای است و ممیزی کل دسته Page with redirect همچنان باز است.


## 9. تکمیل نمونه‌گیری Page with redirect — 2026-12-09

این بخش یافته‌های تکمیلی بررسی‌شده در 2026-12-09 را به نمونه‌های سه‌گانه بخش ۸ اضافه می‌کند. داده‌های این بخش از URL Inspection و بررسی مرورگر توسط کاربر آمده‌اند.

### 9.1 پنج نمونه تکمیلی با الگوی اسلش انتهایی

پس از سه نمونه تفصیلی بخش ۸، پنج URL دیگر از فهرست نمونه‌های GSC بررسی شدند. طبق گزارش کاربر، هر پنج مورد نیز از الگوی یکسان‌سازی نسخه بدون اسلش به نسخه دارای اسلش انتهایی پیروی می‌کردند.

- تعداد نمونه‌های این الگو در بررسی فعلی: دست‌کم ۷ مورد (دو نمونه تفصیلی Account و Legal در بخش ۸، به‌علاوه پنج نمونه تکمیلی).
- جزئیات URLها و مقصدهای پنج نمونه تکمیلی در یادداشت مکالمه ثبت نشده است؛ بنابراین از درج URL یا جزئیات فنی تأییدنشده خودداری می‌شود.
- این پنج مورد گزارش کاربر هستند و در این سند به‌عنوان بررسی تفصیلی مستقل URL Inspection ثبت نمی‌شوند.

### 9.2 نمونه غیرعادی: تکرار نام دامنه در مسیر URL

**URL ثبت‌شده در نمونه‌های Page with redirect:**

`https://amagestate.com/amagestate.com/account/01KE3WMMPY8XTT8JBA6KKNBA58/`

نتایج URL Inspection:

- URL is not on Google؛ Page is not indexed: Page with redirect
- Sitemaps: No referring sitemaps detected
- Referring pages:
  - `https://amagestate.com/account/01KE3WMMPY8XTT8JBA6KKNBA58/`
  - `https://amagestate.com/account/01KE3WMMPY8XTT8JBA6KKNBA58`
- Last crawl: 2026-12-08 11:17:15
- Crawled as: Googlebot smartphone
- Crawl allowed: Yes
- Page fetch: Successful
- Indexing allowed: Yes
- User-declared canonical و Google-selected canonical:
  `https://amagestate.com/account/01KE3WMMPY8XTT8JBA6KKNBA58/`

**URL مقصد صحیح:**

`https://amagestate.com/account/01KE3WMMPY8XTT8JBA6KKNBA58/`

- URL is on Google؛ Page is indexed
- HTTPS معتبر است.
- Breadcrumbs: یک مورد معتبر
- Profile page: یک مورد معتبر

**برداشت:** URL دارای بخش تکراری `/amagestate.com/` در مسیر است و به URL صحیح حساب کاربری مرتبط می‌شود؛ مقصد صحیح ایندکس شده است. این یک الگوی غیرعادی است، اما منشأ تولید URL هنوز مشخص نیست. وجود Referring pages به‌تنهایی محل دقیق لینک یا عامل تولید مسیر را ثابت نمی‌کند.

**اقدام لازم:** در بررسی HTTP و لینک‌سازی داخلی، مشخص شود این URL چگونه ساخته یا منتشر شده است؛ از جمله بررسی لینک‌های داخلی، داده‌های ذخیره‌شده، قالب‌های URLسازی و هرگونه پردازش اشتباه URL مطلق به‌عنوان مسیر نسبی. تا پیش از یافتن منشأ، علت به بخش خاصی از کد نسبت داده نشود.

### 9.3 بررسی مسیر ریشه دامنه و صفحه /overview/

**URL ریشه:**

`https://amagestate.com/`

نتایج URL Inspection:

- URL is not on Google؛ Page is not indexed: Page with redirect
- Sitemaps: Temporary processing error
- Referring pages ثبت‌شده:
  1. `https://amagestate.com/account/01KJHXJ1H2262K9DK605H7Q1H3/`
  2. `https://amagestate.com/ask/1H2S1VA3Y9X8HFX5B1AC2QJXCD/`
  3. `https://amagestate.com/overview/`
  4. `https://amagestate.com/account/01KJHXJ1G05569CBBJSWTC85WA/`
  5. `https://amagestate.com/ask/00ZYVDD9W8EBN0DTZ8EC2NH1MG/`
  6. `https://amagestate.com/ask/5FSABYGKXJ8RBNGQ20TXA63Z8A/`
  7. `https://amagestate.com/account/01KE3WMN2B1WN4CQCGZYHHM5ZQ/`
  8. `https://amagestate.com/account/01KJHXJ34W1X876KH2D0CX9WSY/`
  9. `https://amagestate.com/account/01KJHXJ1P38726XM3RXFF6R0TY/`
  10. `https://amagestate.com/account/01KE3WMP92F2EKJ3FS4FD98C59/`
- Last crawl: 2026-12-09 03:13:14
- Crawled as: Googlebot smartphone
- Crawl allowed: Yes؛ Page fetch: Successful؛ Indexing allowed: Yes
- User-declared canonical: `https://amagestate.com/overview/`
- Google-selected canonical: `https://amagestate.com/`

کاربر سه صفحه از Referring pages بالا (دو مسیر Account و یک مسیر Ask) را جداگانه بررسی کرد و گزارش داد هر سه URL در گوگل ایندکس و از نظر اطلاعات بررسی‌شده عادی بودند. این بررسی محدود به همان سه نمونه است؛ فهرست GSC حداکثر ۱۰۰۰ ردیف نمونه نمایش می‌دهد.

**URL مقصد /overview:**

`https://amagestate.com/overview/`

- URL is on Google؛ Page is indexed
- Referring pages شامل:
  - `https://amagestate.com/ask/tag/ask-tag-3f6781510fb379e8/`
  - `https://amagestate.com/ask/`
  - `https://amagestate.com/wiki/landlord-tenant-rights-iran-guide/`
  - `https://amagestate-client.dev.alih.net/overview/`
  - `https://amagestate.com/`
- Crawl time: 2026-12-09 03:13:14
- Crawl allowed: Yes؛ Page fetch: Successful؛ Indexing allowed: Yes
- User-declared canonical و Google-selected canonical: خود URL `/overview/`
- HTTPS و یک Breadcrumb معتبر گزارش شده‌اند.
- آدرس `amagestate-client.dev.alih.net` خارج از Property فعلی است؛ در نتیجه URL Inspection آن در Property آماگ قابل بررسی نیست. صرف حضور آن در Referring pages اثبات‌کننده مشکل نیست.

کاربر با بازکردن URL ریشه و مسیرهای مورد بررسی در مرورگر مشاهده کرد که مقصد نهایی `https://amagestate.com/overview/` است.

**برداشت فعلی:** شواهد با انتقال مسیر ریشه `/` به صفحه `/overview/` سازگارند و مقصد `/overview/` ایندکس شده و canonical خودارجاع دارد. بااین‌حال، کد HTTP واقعی (301/302/307/308)، تعداد hopها و دائمی یا موقت بودن Redirect هنوز با بررسی پاسخ HTTP تأیید نشده است. تفاوت canonical اعلام‌شده و انتخاب‌شده برای URL ریشه باید در چارچوب Redirect تفسیر شود و به‌تنهایی نشانه خطای canonical در مقصد نیست.

### 9.4 پیام Temporary processing error در Sitemaps

در URL Inspection چند URL مبدأ از دسته Page with redirect، از جمله نمونه‌های بخش ۸ و URL ریشه، عبارت `Temporary processing error` را در بخش Sitemaps نشان دادند.

در مقابل، در بررسی مستقل گزارش اصلی Sitemaps در 2026-12-08، هر ۱۸ ردیف ثبت‌شده (۶ RSS و ۱۲ XML Sitemap) دارای وضعیت Success بودند.

این دو مشاهده لزوماً متناقض نیستند؛ پیام URL Inspection یک وضعیت پردازش/نمایش مرتبط با همان URL است و به‌تنهایی شکست واقعی فایل Sitemap را ثابت نمی‌کند. علت دقیق این پیام با داده‌های فعلی مشخص نیست. وضعیت Success در گزارش اصلی Sitemaps نیز به معنی ایندکس‌شدن تمام URLهای فایل نیست.

### 9.5 جمع‌بندی نمونه‌گیری تا 2026-12-09

| الگو | تعداد/وضعیت مشاهده‌شده | نتیجه فعلی |
|---|---:|---|
| Account بدون اسلش به نسخه دارای اسلش | یک نمونه تفصیلی + پنج نمونه تکمیلی از دو گروه | مقصدها طبق بررسی‌های گزارش‌شده الگوی canonical اسلش‌دار دارند؛ پنج نمونه تکمیلی فاقد جزئیات مستقل در این سندند |
| Legal بدون اسلش به نسخه دارای اسلش | یک نمونه تفصیلی | مقصد Indexed |
| URL فارسی قدیمی به مسیر Wiki | یک نمونه تفصیلی | مقصد Indexed |
| تکرار `/amagestate.com/` در مسیر Account | یک نمونه تفصیلی | URL غیرعادی به URL صحیح حساب مرتبط است؛ منشأ نامشخص |
| ریشه دامنه به `/overview/` | یک مورد ویژه | مقصد Indexed؛ کاربر Redirect را در مرورگر مشاهده کرده؛ کد HTTP تأیید نشده |

سه نمونه تفصیلی اولیه در بخش ۸، پنج نمونه تکمیلی گزارش‌شده، یک URL دارای دامنه تکراری و مورد جداگانه ریشه دامنه بررسی شده‌اند. این نمونه‌گیری نماینده آماری کل 480,974 URL نیست. جدول Examples در GSC نیز حداکثر ۱۰۰۰ ردیف را نمایش می‌دهد؛ بنابراین مشاهده‌نشدن مورد غیرعادی در نمونه‌های محدود، نبود آن در کل مجموعه را ثابت نمی‌کند.

### 9.6 چک‌لیست بررسی HTTP در مرحله بعد

برای نمونه‌های منتخب، با اولویت URLهای زیر بررسی فنی انجام شود:

1. URLهای بدون اسلش در Account و Legal و مقصد دارای اسلش.
2. URL قدیمی فارسی و مقصد Wiki.
3. URL دارای مسیر تکراری `/amagestate.com/account/` و مقصد صحیح Account.
4. مسیر ریشه `/` و مقصد `/overview/`.

مواردی که باید ثبت شوند:

- کد وضعیت پاسخ مبدأ: 301، 302، 307 یا 308.
- مقدار دقیق هدر `Location` و مقصد هر مرحله.
- تعداد hopها و وجود یا نبود زنجیره یا حلقه Redirect.
- کد وضعیت مقصد نهایی و قابلیت دسترسی آن.
- هماهنگی canonical مقصد با URL نهایی.
- اینکه لینک‌های داخلی و Sitemapها به URL نهایی اشاره می‌کنند، نه نسخه‌ای که Redirect می‌شود.
- منشأ لینک یا URL تولیدکننده مسیر تکراری `/amagestate.com/`.
- دائمی یا موقت بودن Redirect ریشه دامنه به `/overview/` و انطباق آن با تصمیم محصول.

**تصمیم موقت:** Redirectهای مشاهده‌شده صرفاً به دلیل قرارگرفتن در Page with redirect حذف یا تغییر داده نشوند. در این مرحله، مقصدهای ایندکس‌شده و الگوهای ظاهراً عمدی از موارد غیرعادی جدا شده‌اند؛ اصلاح فقط پس از تأیید پاسخ HTTP و منشأ URL انجام شود.


## 10. بررسی دسته Not found (404) — 2026-12-09

### 10.1 وضعیت گزارش در GSC

- مسیر گزارش: Pages > Not found (404)
- تعداد صفحات در Snapshot: **420,978** (رابط کاربری به‌صورت گرد‌شده 421K نمایش می‌دهد).
- Last update: 2026-12-04
- Validation: Failed
- Started: 2026-10-27
- Failed: 2026-11-07
- فهرست Examples در رابط کاربری: 1 تا 1000 از 1000 ردیف نمایش‌داده‌شده.

### 10.2 بررسی ساختار URLهای نمونه

کاربر ساختار URLهای هر ۱۰۰۰ ردیف قابل مشاهده در Examples را به‌صورت فهرستی بررسی کرد. طبق گزارش او، تقریباً تمام نمونه‌ها از یک الگوی مشابه پیروی می‌کردند: URLهای مسیر `/expert` همراه پارامترهای جست‌وجو و فیلتر، از جمله `q`، `province`، `city` و در بعضی موارد `user_role`.

۱۰ نمونه ابتدایی گزارش نیز همین الگو را نشان می‌دادند؛ برای مثال:

- `/expert?user_role=پیمانکار&q=پیمانکار ساختمان&province=لرستان&city=سپیددشت`
- `/expert?q=کارشناس رسمی ترافیک دادگستری&province=اردبیل&city=ثمرین`
- `/expert?q=مشاور ملک&province=خوزستان&city=سماله`
- `/expert?q=کارشناس سقوط از ارتفاع&province=اصفهان&city=انارک`
- `/expert?user_role=تامین کننده&q=نمای کامپوزیت&province=تهران&city=رودهن`

**محدودیت مهم:** بررسی ۱۰۰۰ نمونه در این مرحله صرفاً بررسی ساختار URLها در فهرست بوده است؛ URL Inspection و Live Test برای تک‌تک این ۱۰۰۰ URL انجام نشده است. بنابراین نمی‌توان ادعا کرد پاسخ HTTP همه آن‌ها جداگانه تأیید شده است. بااین‌حال، تکرار الگوی URL در کل فهرست قابل مشاهده، شواهد قوی از منشأ یا ساختار مشترک این مجموعه فراهم می‌کند.

### 10.3 بررسی تفصیلی نمونه اول

**URL:**

`https://amagestate.com/expert?user_role=پیمانکار&q=پیمانکار ساختمان&province=لرستان&city=سپیددشت`

نتایج URL Inspection ذخیره‌شده:

- URL is not on Google
- Page is not indexed: Not found (404)
- No referring sitemaps detected
- Referring page: None detected
- Last crawl: 2026-12-05 21:02:09
- Crawled as: Googlebot smartphone
- Crawl allowed: Yes
- Page fetch: Failed: Not found (404)
- Indexing allowed: N/A
- Canonical: N/A

نتیجه Live Test در 2026-12-09:

- URL is not available to Google
- Page cannot be indexed: Not found (404)
- Crawl allowed: Yes
- Page fetch: Failed: Not found (404)
- زمان تست: 2026-12-09 11:39:08

**نتیجه:** برای این نمونه مشخص، پاسخ 404 هم در داده خزش قبلی GSC و هم در Live Test تأیید شده است؛ بنابراین وضعیت صرفاً یک گزارش تاریخی یا منقضی‌شده نیست.

### 10.4 سابقه تغییر قابلیت صفحات ترکیبی کاردان

طبق توضیح کاربر، آماگ در گذشته صفحاتی ترکیبی بر اساس موضوع، نقش و موقعیت جغرافیایی تولید می‌کرد؛ نمونه‌هایی مانند «بهترین وکیل شهر مشهد» یا «بهترین وکیل طلاق تهران». این قابلیت بعداً به دلیل نگرانی از مصرف Crawl Budget توسط تعداد زیاد صفحات ترکیبی متوقف شد.

توقف تولید صفحات ترکیبی به معنی ازکارافتادن کامل فیلترهای کاردان نیست. قابلیت فیلتر و جست‌وجوی کاربران همچنان فعال است؛ اما URLهای حاصل از فیلتر فعلی لزوماً صفحه فرود مستقل و قابل ایندکس محسوب نمی‌شوند.

### 10.5 مقایسه با ساختار فعلی فیلترهای کاردان

کاربر یک URL فیلتر فعلی را نیز بررسی کرد:

`https://amagestate.com/expert/?user_role=تامین%20کننده&province=6aa7f79f891a6513befd1fbcf3&city=8d61fcfe6e5e137e0ba428bbd1`

نتایج URL Inspection ذخیره‌شده:

- وضعیت گزارش‌شده: URL is not on Google؛ URL is unknown to Google
- در داده ذخیره‌شده خزش قبلی وجود نداشت.
- Live Test در 2026-12-09:
  - Page fetch: Successful
  - Crawl allowed: Yes
  - Indexing allowed: No
  - دلیل: `noindex` detected in robots meta tag
  - User-declared canonical: `https://amagestate.com/expert/`

**تفاوت ساختاری دو الگو:**

| ویژگی | URLهای قدیمی گزارش 404 | URL فیلتر فعلی |
|---|---|---|
| مسیر | `/expert` | `/expert/` |
| پارامتر جست‌وجوی متنی `q` | در نمونه‌ها وجود دارد | در نمونه بررسی‌شده وجود ندارد |
| مقادیر استان و شهر | نام متنی فارسی | شناسه |
| پاسخ Live Test | 404 در نمونه تفصیلی | Successful |
| اجازه ایندکس | N/A به علت 404 | No؛ به علت noindex |
| canonical | N/A | مسیر پایه `/expert/` |

**برداشت:** شواهد فعلی با تفاوت میان ساختار قدیمی URLهای ترکیبی/جست‌وجویی و ساختار فعلی فیلترهای کاردان سازگار است. در ساختار فعلی، فیلتر برای استفاده کاربر فعال است، اما URL نمونه با noindex از ایندکس خارج شده و canonical آن به صفحه پایه کاردان اشاره می‌کند. در مقابل، نمونه قدیمی بررسی‌شده دیگر صفحه قابل دسترسی نیست و 404 برمی‌گرداند.

### 10.6 تفکیک یافته قطعی، برداشت و موارد حل‌نشده

**یافته‌های تأییدشده:**

1. گزارش GSC در Snapshot مورد بررسی 420,978 URL در دسته Not found (404) دارد.
2. ساختار هر ۱۰۰۰ نمونه قابل مشاهده در فهرست، طبق بررسی کاربر، تقریباً یک الگوی تکرارشونده از URLهای `/expert` دارای پارامترهای جست‌وجو و فیلتر است.
3. نمونه تفصیلی اول در URL Inspection و Live Test پاسخ 404 داشته است.
4. قابلیت فیلتر فعلی کاردان فعال است؛ URL فیلتر آزمایش‌شده با موفقیت دریافت شده، اما به علت noindex اجازه ایندکس ندارد و canonical آن مسیر پایه `/expert/` است.
5. کاربر اعلام کرده تولید صفحات ترکیبی قدیمی به دلیل نگرانی از مصرف Crawl Budget متوقف شده است.

**برداشت مبتنی بر شواهد:**

- احتمالاً بخش قابل‌توجهی از این دسته 404 به URLهای ساختار قدیمی جست‌وجو/صفحات ترکیبی کاردان مربوط است که پس از توقف آن قابلیت دیگر پاسخ قابل دسترسی ندارند.
- ساختار فعلی فیلترها از نظر ایندکس‌پذیری با ساختار قدیمی تفاوت دارد: URL فیلتر فعلی پاسخ موفق می‌گیرد، اما noindex است.

**مواردی که هنوز تأیید نشده‌اند:**

- بررسی ساختاری ۱۰۰۰ ردیف، به‌تنهایی ثابت نمی‌کند تمام 420,978 URL از همین الگو هستند.
- پاسخ HTTP تمام ۱۰۰۰ نمونه به‌صورت مستقل تست نشده است.
- منشأ کشف URLهای قدیمی، لینک داخلی فعلی، Sitemap قدیمی، بک‌لینک یا سابقه خزش گوگل هنوز مشخص نیست. در نمونه تفصیلی اول، GSC هیچ Referring page یا Sitemapی گزارش نکرد.
- هنوز تصمیم فنی درباره رفتار مطلوب URLهای قدیمی (حفظ 404، پاسخ 410 یا Redirect در موارد دارای جایگزین دقیق) با دولوپر تأیید نشده است.

### 10.7 پرسش‌ها و اقدامات بعدی

1. از دولوپر تأیید شود ساختار قدیمی URLهای `/expert` همراه `q` و نام متنی استان/شهر عمداً بازنشسته شده است یا خیر.
2. مشخص شود پاسخ 404 برای این URLهای قدیمی تصمیم عمدی محصول/فنی است یا پیامد حذف ناخواسته مسیر.
3. منشأ URLها بررسی شود: لینک‌های داخلی، Sitemapهای قدیمی، داده‌های ذخیره‌شده، منابع خارجی و لاگ‌های خزش.
4. اگر برای یک URL قدیمی جایگزین دقیق و معادل وجود دارد، امکان Redirect مستقیم به همان جایگزین بررسی شود؛ از Redirect انبوه همه جست‌وجوهای نامرتبط به صفحه اصلی یا صفحه پایه خودداری شود.
5. اگر URL واقعاً حذف شده و جایگزین معادل ندارد، درباره مناسب‌بودن حفظ 404 یا استفاده از 410 با توجه به سیاست سایت تصمیم‌گیری شود؛ تغییر کد وضعیت بدون بررسی ضرورت ندارد.
6. چند نمونه از دسته 404 خارج از الگوی `/expert` نیز بررسی شود تا مشخص شود این الگو فقط بخش بزرگی از نمونه‌ها را توضیح می‌دهد یا دسته‌های دیگری هم وجود دارند.

**وضعیت بررسی:** الگوی مشترک در ساختار ۱۰۰۰ نمونه قابل مشاهده شناسایی شده و یک نمونه به‌صورت تفصیلی با Live Test تأیید شده است. منشأ و گستره واقعی این الگو در کل 420,978 URL و تصمیم اصلاحی نهایی همچنان نیازمند بررسی است.


## 11. به‌روزرسانی وضعیت Page indexing و بررسی مجدد 404 — 2026-12-22

این بخش Snapshot جدید گزارش Pages و یافته‌های بررسی مجدد دسته Not found (404) را ثبت می‌کند. بخش‌های قبلی سند و خط مبنای 2026-12-08 بدون تغییر حفظ شده‌اند.

### 11.1 Snapshot جدید کل Page indexing

**تاریخ دریافت داده:** 2026-12-22  
**Property:** `https://amagestate.com/`  
**منبع:** Google Search Console > Pages > Page indexing

| Reason | Pages در 2026-12-08 | Pages در 2026-12-22 | تغییر |
|---|---:|---:|---:|
| Not found (404) | 420,978 | 481,559 | +60,581 |
| Page with redirect | 480,974 | 423,099 | -57,875 |
| Excluded by ‘noindex’ tag | 207,430 | 213,382 | +5,952 |
| Alternate page with proper canonical tag | 102,318 | 69,945 | -32,373 |
| Server error (5xx) | 42,183 | 42,153 | -30 |
| Duplicate without user-selected canonical | 15 | 15 | 0 |
| Duplicate, Google chose different canonical than user | 138,444 | 116,919 | -21,525 |
| Crawled - currently not indexed | 75,875 | 101,839 | +25,964 |
| Redirect error | 1 | 1 | 0 |
| Soft 404 | 5,435 | 3,775 | -1,660 |
| Blocked due to access forbidden (403) | 4 | 4 | 0 |
| Blocked due to other 4xx issue | 2 | 2 | 0 |
| Discovered - currently not indexed | 63,159 | 60,160 | -2,999 |
| **جمع Not indexed** | **1,536,818** | **1,512,853** | **-23,965** |

مجموع جدید از جمع ۱۳ ردیف گزارش محاسبه شده است. تعداد کل Not indexed نسبت به Snapshot قبلی 23,965 مورد، معادل حدود 1.56% کاهش یافته است.

**نکته تفسیر:** کاهش مجموع Not indexed به‌تنهایی اثبات بهبود فنی یا افزایش ایندکس نیست. جابه‌جایی URLها میان دسته‌های گزارش، تغییر وضعیت خزش و تغییرات واقعی می‌توانند در اعداد نقش داشته باشند. برای مثال، افزایش 404 هم‌زمان با کاهش Page with redirect مشاهده شده است؛ اما داده فعلی ثابت نمی‌کند این دو تغییر مستقیماً به یکدیگر مربوط‌اند.

### 11.2 وضعیت جدید دسته Not found (404)

اطلاعات نمایش‌داده‌شده در GSC در 2026-12-22:

- Affected pages: حدود **482K**؛ مقدار دقیق جدول Snapshot: **481,559**
- Validation: **Failed**
- Started: **2026-10-27**
- Failed: **2026-11-07**
- آخرین تاریخ خزش ۱۰ نمونه نمایش‌داده‌شده: بین 2026-12-19 و 2026-12-21

مقایسه با Snapshot قبلی 2026-12-08: تعداد 404 از 420,978 به 481,559 افزایش یافته است؛ یعنی **60,581 URL بیشتر** (حدود 14.4% رشد نسبت به مقدار قبلی).

### 11.3 نمونه‌های جدید GSC در 2026-12-22

هر ۱۰ نمونه نمایش‌داده‌شده در گزارش جدید، URLهایی از مسیر `/expert` با پارامترهای جست‌وجو و فیلتر هستند. نمونه‌ها شامل ترکیب‌هایی از `user_role`، `q`، `province` و `city` هستند.

| ردیف | الگوی نمونه URL | Last crawled |
|---:|---|---|
| 1 | `/expert?user_role=مهندس آب&q=مهندس آب&province=اصفهان&city=زیباشهر` | 2026-12-19 |
| 2 | `/expert?user_role=کارشناس رسمی دادگستری&q=کارشناس آلودگی صوتی ساختمان&province=آذربایجان شرقی&city=هشترود` | 2026-12-19 |
| 3 | `/expert?q=فروشنده لوستر&province=کرمانشاه&city=قصرشیرین` | 2026-12-19 |
| 4 | `/expert?user_role=تامین کننده&q=داربست فروش&province=یزد&city=بهاباد` | 2026-12-19 |
| 5 | `/expert?user_role=مهندس نقشه بردار&province=مرکزی&city=قورچی باشی` | 2026-12-20 |
| 6 | `/expert?q=وکیل دادگستری&province=آذربایجان غربی&city=نازک علیا` | 2026-12-20 |
| 7 | `/expert?q=تهویه مطبوع فروش&province=کرمان&city=شهداد` | 2026-12-19 |
| 8 | `/expert?q=کارشناس تصادف به پارکینگ&province=اصفهان&city=خمینی شهر` | 2026-12-21 |
| 9 | `/expert?user_role=کارشناس رسمی دادگستری&q=تشخیص اصالت اثرانگشت&province=فارس&city=گله دار` | 2026-12-19 |
| 10 | `/expert?user_role=تامین کننده&q=ابزار&province=سیستان و بلوچستان&city=زابل` | 2026-12-20 |

این ۱۰ URL از نظر ساختاری با الگوی غالب نمونه‌های بررسی‌شده در 2026-12-09 سازگارند. مشاهده مجدد همین الگو، تداوم حضور URLهای پارامتری قدیمی `/expert` در نمونه‌های گزارش 404 را نشان می‌دهد؛ اما به‌تنهایی نماینده تمام 481,559 URL نیست.

### 11.4 تأیید هر ۱۰ نمونه با OpenSEO / داده URL Inspection سرچ کنسول

در 2026-12-22، هر ۱۰ URL بالا با ابزار OpenSEO متصل به Property آماگ بررسی شدند. ابزار داده وضعیت ثبت‌شده در Google Search Console URL Inspection را بازگرداند؛ این بررسی Live Test یا خزش مستقل لحظه‌ای سرور نبود.

نتیجه برای هر ۱۰ URL یکسان بود:

- `coverageState`: `Not found (404)`
- `pageFetchState`: `NOT_FOUND`
- `robotsTxtState`: `ALLOWED`
- `crawledAs`: `MOBILE`
- `lastCrawlTime`: از 2026-12-19 تا 2026-12-21

بنابراین برای هر ۱۰ نمونه، GSC وضعیت 404 را ثبت کرده و robots.txt مانع خزش نبوده است. مقدار `NOT_FOUND` نشان می‌دهد در آخرین خزش ثبت‌شده، دریافت صفحه با نتیجه Not Found مواجه شده است.

**محدودیت:** این ابزار داده موجود در URL Inspection را می‌خواند و جایگزین Live Test نیست. کد پاسخ زنده فعلی سرور، هدرهای HTTP یا وضعیت تمام URLهای دسته را از این بررسی نمی‌توان نتیجه گرفت.

### 11.5 جمع‌بندی مقایسه‌ای و سطح اطمینان

**یافته‌های تأییدشده:**

1. تعداد گزارش‌شده 404 در Snapshot جدید 481,559 است؛ در Snapshot قبلی 420,978 بود.
2. هر ۱۰ نمونه جدید در GSC از الگوی URLهای پارامتری `/expert` پیروی می‌کنند.
3. هر ۱۰ نمونه در داده URL Inspection با `Not found (404)` و `NOT_FOUND` ثبت شده‌اند.
4. robots.txt برای هر ۱۰ نمونه اجازه خزش داده است.
5. آخرین خزش ثبت‌شده این نمونه‌ها بین 19 تا 21 دسامبر 2026 بوده است.

**برداشت مبتنی بر شواهد:**

- الگوی مشاهده‌شده با بررسی ۱۰۰۰ نمونه قابل مشاهده در 2026-12-09 سازگار است؛ در هر دو نوبت، URLهای پارامتری مسیر `/expert` در نمونه‌های 404 غالب بوده‌اند.
- شواهد موجود از این فرضیه پشتیبانی می‌کنند که URLهای قدیمی جست‌وجو/فیلتر ترکیبی کاردان بخش مهمی از این گروه را تشکیل می‌دهند.
- این نمونه‌ها نشان می‌دهند وضعیت 404 برای URLهای منتخب در آخرین خزش ثبت‌شده همچنان برقرار بوده است؛ نه اینکه فقط رکوردهای منقضی‌شده در گزارش باقی مانده باشند.

**موارد اثبات‌نشده:**

- مشخص نیست چه سهمی از کل 481,559 URL به همین الگو مربوط است.
- افزایش 60,581 موردی را نمی‌توان صرفاً به تولید URLهای جدید یا تبدیل Redirectها به 404 نسبت داد.
- داده فعلی علت افزایش یا تاریخ شروع دقیق آن را مشخص نمی‌کند.
- نمودار روند تعداد 404 در این بررسی از طریق OpenSEO قابل بازیابی نبود؛ بنابراین درباره جهش ناگهانی یا رشد تدریجی نتیجه‌ای ثبت نمی‌شود.
- وضعیت زنده HTTP برای تمام نمونه‌ها با Live Test مستقل بررسی نشده است.

### 11.6 تصمیم و اقدام بعدی

- تصمیم قبلی درباره URLهای قدیمی جست‌وجو و فیلتر ترکیبی `/expert` فعلاً تغییر نمی‌کند؛ برای این نمونه‌ها درخواست ایندکس مطرح نیست.
- صرف افزایش عدد 404، دلیل کافی برای Redirect انبوه یا تغییر کد پاسخ نیست.
- اگر URL قدیمی جایگزین دقیق و معادل ندارد، Redirect عمومی به صفحه اصلی یا صفحه پایه `/expert/` نباید بدون ارزیابی ارتباط محتوایی انجام شود.
- بررسی بعدی باید به دسته `Crawled - currently not indexed` با مقدار جدید 101,839 URL منتقل شود؛ افزایش این گروه نسبت به Snapshot قبلی 25,964 مورد است.
- برای تحلیل روند زمانی 404، نمودار GSC باید جداگانه بررسی شود؛ OpenSEO در این مرحله فقط وضعیت URLهای نمونه را تأیید کرده است.

**وضعیت بررسی 404 تا 2026-12-22:** الگوی URLهای پارامتری `/expert` در نمونه‌های جدید تکرار شده و وضعیت 404 هر ۱۰ نمونه با داده URL Inspection تأیید شده است. ماهیت کل مجموعه و علت افزایش تعداد همچنان قطعی نیست.


## 12. تکمیل URL Inspection و بررسی پنج مقاله دانشنامه — 2026-12-22

این بخش وضعیت هفت URL منتخب را در داده URL Inspection متصل به Search Console از طریق OpenSEO ثبت می‌کند. این نتایج Snapshot داده URL Inspection هستند و Live Test جدید محسوب نمی‌شوند.

### 12.1 وضعیت هفت URL بررسی‌شده

| نوع URL | تعداد | نتیجه Coverage | Indexing state |
|---|---:|---|---|
| پروفایل Account نمونه | 1 | Excluded by ‘noindex’ tag | BLOCKED_BY_META_TAG |
| پروفایل Account دیگر | 1 | Submitted and indexed | INDEXING_ALLOWED |
| مقاله‌های کانونیکال Wiki | 5 | Submitted and indexed | INDEXING_ALLOWED |

#### نمونه Account با noindex

URL:
`https://amagestate.com/account/215EH5N4PXVQ4AD2D6GEBZFCPY/`

- Coverage: Excluded by ‘noindex’ tag
- Indexing state: BLOCKED_BY_META_TAG
- Last crawl: 2026-12-09T00:49:39Z
- Canonical: همان URL

#### نمونه Account ایندکس‌شده

URL:
`https://amagestate.com/account/01KE3WMTJD7HMR2MQP4WKH0QN5/`

- Coverage: Submitted and indexed
- Indexing state: INDEXING_ALLOWED
- Last crawl: 2026-12-21T14:26:42Z
- Canonical: همان URL

**برداشت:** وضعیت دو نمونه Account یکسان نیست؛ بنابراین نمی‌توان وضعیت یک نمونه noindex را به تمام صفحات Account تعمیم داد. یک پروفایل نمونه در داده ثبت‌شده noindex است و پروفایل دیگر ایندکس شده است.

### 12.2 وضعیت پنج URL کانونیکال دانشنامه

در بررسی OpenSEO مورخ 2026-12-22، هر پنج URL کانونیکال زیر وضعیت `Submitted and indexed` و `INDEXING_ALLOWED` داشتند:

| مقاله | Last crawl (UTC) | Coverage |
|---|---|---|
| `/wiki/transition-to-modern-property-registry/` | 2026-12-12T19:45:38Z | Submitted and indexed |
| `/wiki/area-mismatch-rescission-vs-difference/` | 2026-12-06T11:42:40Z | Submitted and indexed |
| `/wiki/property-defect-arsh-rescission/` | 2026-12-14T13:55:16Z | Submitted and indexed |
| `/wiki/joint-property-share-sale-guide/` | 2026-12-06T05:47:42Z | Submitted and indexed |
| `/wiki/contractual-specific-performance/` | 2026-12-14T20:13:05Z | Submitted and indexed |

**نتیجه محدود:** پنج URL کانونیکال منتخب دانشنامه در زمان داده‌برداری OpenSEO ایندکس‌شده گزارش شده‌اند. این نتیجه درباره همین پنج URL است و نباید به تمام صفحات Wiki یا کل 213,382 URL دسته noindex تعمیم داده شود.

### 12.3 پیوند با بررسی قبلی noindex

در بررسی 65 URL غیر Account از نمونه‌های گروه noindex، داده OpenSEO پیش‌تر نشان داده بود:
- 65 URL درخواست‌شده و 65 نتیجه برگشتی؛ بدون خطای درخواست.
- 65 مورد در Coverage برابر Excluded by ‘noindex’ tag.
- 64 مورد BLOCKED_BY_META_TAG و یک مورد BLOCKED_BY_HTTP_HEADER.
- هر 65 مورد Fetch موفق و robots.txt برای همه ALLOWED.
- مسیرها: 49 expert، 9 place، 6 wiki و 1 overview.
- از 65 مورد، 13 مورد اختلاف میان canonical اعلامی و canonical انتخابی گوگل داشتند: 12 URL پارامتری expert و یک URL مختصاتی place.
- شش URL ثبت‌شده در مسیر Wiki مربوط به پنج مقاله مستقل بودند؛ پنج نسخه کانونیکال این مقالات در Snapshot 2026-12-22 ایندکس‌شده گزارش شده‌اند.

**محدودیت:** این داده‌ها از نمونه‌گیری URLهای مشخص آمده‌اند؛ برای تعیین وضعیت کل گروه noindex یا روند تمام URLهای Wiki کافی نیستند.


## 13. بازبینی مجدد نمونه‌های سه گروه بررسی‌شده — 2026-12-22

در ادامه Snapshot جدید Page indexing، نمونه‌های قبلاً بررسی‌شده در سه گروه Page with redirect، Not found (404) و Excluded by noindex با OpenSEO و داده URL Inspection متصل به Search Console دوباره بررسی شدند. این ابزار وضعیت ثبت‌شده در آخرین بازرسی گوگل را می‌خواند و Live Test یا درخواست HTTP زنده نیست.

### 13.1 Page with redirect — بازبینی ۱۰ نمونه قبلی

هر ۱۰ URL همچنان در داده URL Inspection با Coverage برابر `Page with redirect` گزارش شدند. در همه موارد robots.txt اجازه خزش داده و Page fetch برابر SUCCESSFUL بوده است.

| URL مبدأ | آخرین خزش (UTC) | Canonical اعلامی و انتخابی گوگل |
|---|---|---|
| `/account/01KE3WMM44JP51M6RSFWGHSTSX` | 2026-12-21T15:10:47Z | نسخه دارای اسلش انتهایی |
| `/legal/property-area-shortage-claim-ruling` | 2026-12-22T01:47:06Z | نسخه دارای اسلش انتهایی |
| `/legal/banking-regulations-cooperation-fund` | 2026-12-06T03:40:59Z | نسخه دارای اسلش انتهایی |
| `/account/01KJHXJ61EXB4H2F71RJZVJ2A7` | 2026-12-06T03:12:48Z | نسخه دارای اسلش انتهایی |
| `/account/01KE3WMN6JAJYT9YMZB7EVH7Y2` | 2026-12-19T01:43:14Z | نسخه دارای اسلش انتهایی |
| `/account/01KE3WMMG17WH5V7F5DV9PGT4T` | 2026-12-14T22:22:20Z | نسخه دارای اسلش انتهایی |
| `/ماه-گرفتگی-و-ماه-خونین/` | 2026-12-21T23:05:23Z | `/wiki/blood-moon-lunar-eclipse-explained/` |
| `/account/01KE3WMJ3EGG0PG7ZAR80CXHAB` | 2026-12-18T08:43:12Z | نسخه دارای اسلش انتهایی |
| `/account/01KJHXJ3KXC0CERGFWFZ8XM7SG` | 2026-12-18T08:43:26Z | نسخه دارای اسلش انتهایی |
| `/account/01KE3WMMM9K7CC3MD4D98GKT9P` | 2026-12-15T04:04:44Z | نسخه دارای اسلش انتهایی |

**نکته:** برای نمونه `/account/01KJHXJ61EXB4H2F71RJZVJ2A7`، Google-selected canonical در نتیجه جدید بدون اسلش انتهایی گزارش شده، در حالی که user-declared canonical نسخه دارای اسلش است. این یک اختلاف میان canonical اعلامی و انتخابی است و باید جدا از الگوی معمول حذف/افزودن اسلش بررسی شود.

در ۹ نمونه دیگر، canonical اعلامی و انتخابی گوگل برابر نسخه دارای اسلش انتهایی یا مقصد URL قدیمی بوده‌اند. این داده‌ها نوع پاسخ HTTP نهایی 301 یا 302 را مشخص نمی‌کنند؛ بنابراین نوع دقیق Redirect از این بررسی قابل تعیین نیست.

### 13.2 Not found (404) — بازبینی ۱۰ نمونه قبلی

هر ۱۰ URL پارامتری `/expert` همچنان در داده URL Inspection با Coverage برابر `Not found (404)`، Fetch برابر `NOT_FOUND` و robots برابر `ALLOWED` گزارش شدند.

| نمونه | آخرین خزش (UTC) | Coverage |
|---|---|---|
| expert با query مهندس آب و شهر زیباشهر | 2026-12-19T15:02:08Z | Not found (404) |
| expert با query آلودگی صوتی و شهر هشترود | 2026-12-21T16:42:47Z | Not found (404) |
| expert با query فروشنده لوستر و شهر قصرشیرین | 2026-12-19T14:35:50Z | Not found (404) |
| expert با query داربست فروش و شهر بهاباد | 2026-12-20T18:04:24Z | Not found (404) |
| expert با query مهندس نقشه‌بردار و شهر قورچی‌باشی | 2026-12-20T14:33:03Z | Not found (404) |
| expert با query وکیل دادگستری و شهر نازک‌علیا | 2026-12-20T14:52:49Z | Not found (404) |
| expert با query تهویه مطبوع و شهر شهداد | 2026-12-19T14:14:19Z | Not found (404) |
| expert با query کارشناس تصادف و شهر خمینی‌شهر | 2026-12-21T20:25:18Z | Not found (404) |
| expert با query تشخیص اصالت اثرانگشت و شهر گله‌دار | 2026-12-19T14:07:55Z | Not found (404) |
| expert با query ابزار و شهر زابل | 2026-12-20T14:04:09Z | Not found (404) |

**نتیجه:** وضعیت هر ۱۰ نمونه نسبت به بررسی قبلی همچنان 404 ثبت شده است. این بازبینی استمرار الگوی نمونه‌های URL پارامتری `/expert` را تأیید می‌کند؛ نه وضعیت تمام 481,559 URL این گروه را.

### 13.3 Excluded by noindex — بازبینی ۱۰ URL منتخب

این ۱۰ URL شامل دو نمونه Account، پنج URL کانونیکال دانشنامه، دو نسخه بدون اسلش از URLهای دانشنامه و یک URL پیش‌نمایش Overview بودند.

| URL / گروه | Coverage جدید | Indexing state | آخرین خزش (UTC) |
|---|---|---|---|
| `/account/4D0ZSW2A6DQYGA5GEED81PBDPR/` | Excluded by noindex | BLOCKED_BY_META_TAG | 2026-12-09T02:08:45Z |
| `/account/215EH5N4PXVQ4AD2D6GEBZFCPY/` | Excluded by noindex | BLOCKED_BY_META_TAG | 2026-12-09T00:49:39Z |
| `/wiki/transition-to-modern-property-registry/` | Submitted and indexed | INDEXING_ALLOWED | 2026-12-12T19:45:38Z |
| `/wiki/area-mismatch-rescission-vs-difference/` | Submitted and indexed | INDEXING_ALLOWED | 2026-12-06T11:42:40Z |
| `/wiki/property-defect-arsh-rescission/` | Submitted and indexed | INDEXING_ALLOWED | 2026-12-14T13:55:16Z |
| `/wiki/joint-property-share-sale-guide/` | Submitted and indexed | INDEXING_ALLOWED | 2026-12-06T05:47:42Z |
| `/wiki/contractual-specific-performance/` | Submitted and indexed | INDEXING_ALLOWED | 2026-12-14T20:13:05Z |
| `/wiki/transition-to-modern-property-registry` | Excluded by noindex | BLOCKED_BY_META_TAG | 2026-12-05T12:05:30Z |
| `/wiki/property-defect-arsh-rescission` | Page with redirect | INDEXING_ALLOWED | 2026-12-14T13:55:16Z |
| `/overview/?p=6697&preview=true` | Excluded by noindex | BLOCKED_BY_HTTP_HEADER | 2026-12-04T13:06:16Z |

**برداشت‌های محدود:**
- دو نمونه Account همچنان در داده ثبت‌شده noindex هستند؛ این نمونه‌گیری سیاست کلی همه پروفایل‌ها را تعیین نمی‌کند.
- هر پنج URL کانونیکال مقاله‌های دانشنامه همچنان Submitted and indexed هستند.
- نسخه بدون اسلش مقاله transition در گروه noindex باقی مانده و canonical آن نسخه اسلش‌دار است.
- نسخه بدون اسلش مقاله property-defect اکنون به‌عنوان Page with redirect گزارش شده و canonical آن نسخه اسلش‌دار است.
- URL پیش‌نمایش Overview با HTTP header noindex گزارش شده است.

### 13.4 جمع‌بندی بازبینی سه گروه

| گروه | نمونه بازبینی‌شده | نتیجه غالب |
|---|---:|---|
| Page with redirect | 10 | هر 10 مورد همچنان Page with redirect |
| Not found (404) | 10 | هر 10 مورد همچنان Not found (404) |
| Excluded by noindex | 10 | ترکیبی: 2 Account noindex، 5 Wiki canonical indexed، 2 نسخه غیرکانونیکال با noindex/redirect، 1 preview noindex |

**محدودیت روش:** این بازبینی بر اساس داده URL Inspection ثبت‌شده در Search Console از طریق OpenSEO است. زمان Last crawl نشان‌دهنده آخرین خزش ثبت‌شده گوگل است، نه زمان اجرای همین بازبینی. این ابزار وضعیت زنده HTTP را مستقلاً آزمایش نمی‌کند.

**وضعیت:** نمونه‌های سه گروه قبلی در 2026-12-22 بازبینی شدند. برای ادامه ممیزی، از این پس گروه‌های بررسی‌نشده بر اساس تعداد URL در Snapshot جدید 2026-12-22 اولویت‌بندی می‌شوند.

## 14. بررسی دسته Duplicate, Google chose different canonical than user — 2026-12-24

این بخش یافته‌های بررسی دسته «Duplicate, Google chose different canonical than user» را ثبت می‌کند. داده‌های این بخش باید از بررسی سایر گروه‌های Not indexed جدا نگه داشته شوند.

### 14.1 Snapshot دسته در گزارش Page indexing

بر اساس Snapshot مورخ 2026-12-22:

- **تعداد URLها:** 116,919
- **Last update گزارش:** 2026-12-18
- **Validation:** Failed
- **شروع اعتبارسنجی:** 2026-10-27
- **زمان شکست اعتبارسنجی:** 2026-11-07

مقایسه با Snapshot قبلی 2026-12-08:

| شاخص | 2026-12-08 | 2026-12-22 | تغییر |
|---|---:|---:|---:|
| Duplicate, Google chose different canonical than user | 138,444 | 116,919 | -21,525 |

کاهش 21,525 موردی معادل حدود 15.5% مقدار قبلی است؛ اما کاهش تعداد این دسته به‌تنهایی اثبات رفع مشکل یا افزایش ایندکس صفحات ارزشمند نیست. ممکن است URLها به دسته‌های دیگر منتقل شده یا وضعیت گزارش تغییر کرده باشد.

### 14.2 الگوی 1,000 نمونه قابل مشاهده در GSC

تحلیل فایل 1,000 ردیف نمونه این گروه نشان داد:

| الگوی مسیر | تعداد | سهم از نمونه |
|---|---:|---:|
| `/account/{ID}/` | 982 | 98.2% |
| `/legal/tag/legal-tag-{hash}/` | 14 | 1.4% |
| `/legal/{slug}-{number}/` | 4 | 0.4% |
| **جمع** | **1,000** | **100%** |

ویژگی‌های نمونه:
- 1,000 URL یکتا در فایل بررسی‌شده وجود داشت.
- تاریخ آخرین خزش نمونه‌ها بین 2026-12-16 تا 2026-12-20 بود.
- در این نمونه، الگوی غالب مربوط به پروفایل‌های مسیر `/account/` بود.
- در بررسی ساختار URLها، پارامترهای Query، تفاوت www/http یا الگوی غالب دیگری از اختلاف اسلش مشاهده نشد.

**محدودیت مهم:** این فایل فقط URL و تاریخ آخرین خزش را در اختیار می‌گذاشت؛ از روی آن نمی‌توان Google-selected canonical هر URL را استخراج کرد. همچنین 1,000 نمونه کمتر از 1% کل 116,919 URL این دسته است و نمایندگی آماری کامل آن اثبات نشده است.

### 14.3 بررسی محتوایی اولیه پروفایل‌ها

در یک بررسی اکتشافی با ابزار Crawl وب‌سایت OpenSEO، محتوای شش URL از سه جفت پروفایل Account دریافت شد. هر شش صفحه در زمان Crawl پاسخ 200 داشتند. ابزار متن استخراج‌شده هر صفحه را تا حدود 1,500 نویسه نمایش می‌داد.

مشاهدات مشترک:
- عنوان صفحات و ساختار قالب در هر جفت بسیار مشابه بود؛ برای مثال عنوان‌های «مشاوران املاک | آماگ» و «سازنده ها | آماگ».
- ابتدای محتوای استخراج‌شده شامل بلوک مشترک «کاردان‌های برتر»، کنترل‌های رتبه‌بندی و لینک‌های مشترک بود.
- توضیحات متا و اطلاعات معرفی مجموعه‌ها در نمونه‌های دریافت‌شده با یکدیگر تفاوت داشتند.
- متن اختصاصی پروفایل‌ها در خروجی محدود Crawl کوتاه بود و متن کامل همه بخش‌های صفحه در دسترس نبود.

طبق توضیح مسئول محصول، ارزش اطلاعاتی بسیاری از پروفایل‌های سازنده و بخشی از مشاوران املاک عمدتاً به اطلاعات تماس، نام خانوادگی/نام مجموعه و مشخصات محدود خلاصه می‌شود. این توضیح، زمینه محصولی مهمی برای بررسی است؛ اما جایگزین اندازه‌گیری محتوای تمام URLها نیست.

### 14.4 تأیید مستقیم Google-selected canonical برای یک URL — 2026-12-24

برای URL زیر، خروجی مستقیم URL Inspection در Google Search Console توسط کاربر ارائه شد:

**URL مورد بررسی:**

`https://amagestate.com/account/01KJHXJ33J9C98B9GAJ4DB09CD/`

**وضعیت گزارش:**
- URL is not on Google
- Page is not indexed
- Page indexing reason: `Duplicate, Google chose different canonical than user`
- Last crawl: 2026-12-20 02:25:44 AM
- Crawled as: Googlebot smartphone
- Crawl allowed: Yes
- Page fetch: Successful
- Indexing allowed: Yes
- User-declared canonical:
  `https://amagestate.com/account/01KJHXJ33J9C98B9GAJ4DB09CD/`
- Google-selected canonical:
  `https://amagestate.com/account/01KJHXJ2XRXVDHM5RT9CFRJ8V0`

**نتیجه قطعی برای همین URL:** گوگل پروفایل با شناسه `01KJHXJ2XRXVDHM5RT9CFRJ8V0` را به‌عنوان Canonical انتخاب کرده است؛ نه URL با شناسه `01KJHXJ2ZZ6YESP082722VVFXF` که در تحلیل قبلی اشتباهاً به‌عنوان Canonical همین صفحه معرفی شده بود.

**اصلاح سابقه:** تطبیق قبلی URL اصلی با شناسه `01KJHXJ2ZZ6YESP082722VVFXF` اشتباه بوده و نباید به‌عنوان شاهد Google-selected canonical این URL استفاده شود. هر مقایسه محتوایی قبلی که بر مبنای این جفت انجام شده، تا زمان بررسی مجدد جفت صحیح، شاهد معتبر برای علت انتخاب Canonical محسوب نمی‌شود.

### 14.5 تفسیر فنی وضعیت

این وضعیت به معنی آن است که:
1. گوگل URL مورد بررسی را خزش کرده و دریافت صفحه موفق بوده است.
2. سایت اجازه خزش و ایندکس را داده است؛ بنابراین علت گزارش‌شده در این نمونه، مسدودبودن robots.txt یا دستور noindex نیست.
3. سایت با User-declared canonical، همین URL را نسخه ترجیحی معرفی کرده است.
4. گوگل با وجود این سیگنال، URL دیگری را به‌عنوان Google-selected canonical ثبت کرده است.
5. در نتیجه، URL اصلی در وضعیت فعلی به‌عنوان صفحه مستقل ایندکس نشده است.

Canonical اعلام‌شده توسط سایت یک سیگنال است و تضمین نمی‌کند گوگل همان URL را انتخاب کند. انتخاب Canonical متفاوت نیز به‌خودی‌خود به معنی جریمه یا خرابی فنی صفحه نیست؛ مسئله، تشخیص گوگل درباره تکراری یا بسیار مشابه بودن صفحات و انتخاب نسخه‌ای دیگر برای نمایندگی آن‌هاست.

### 14.6 زمینه محصولی و فرضیه فعلی

طبق توضیح مسئول آماگ، پروفایل‌های کاردان عمدتاً برای نمایش اطلاعات به کاربران داخل پلتفرم ساخته شده‌اند و جذب ورودی ارگانیک هدف اصلی همه انواع پروفایل نیست. همچنین ورودی ارگانیک مسیر `/account/` در سطح کل مسیر، به‌احتمال زیاد تا حد مهمی از پروفایل کارشناسان و وکلا می‌آید؛ بنابراین آمار تجمیعی این مسیر را نمی‌توان به سازندگان و مشاوران املاک تعمیم داد.

فرضیه فعلی برای بررسی:
- قالب مشترک و حجم کم اطلاعات اختصاصی ممکن است تمایز محتوایی پروفایل برخی سازندگان و مشاوران املاک را از دید گوگل کاهش دهد.
- این فرضیه هنوز برای کل 116,919 URL اثبات نشده است.
- درباره پروفایل کارشناسان و وکلا نباید بر اساس یافته‌های محدود سازندگان و مشاوران املاک تصمیم یکسان گرفت.
- انتخاب Canonical متفاوت برای یک URL، به‌تنهایی ثابت نمی‌کند تمام صفحات یک نوع پروفایل باید noindex شوند.

### 14.7 تصمیم‌ها و اقدامات بعدی

1. فعلاً هیچ تغییر سراسری در Canonical یا noindex مسیر `/account/` پیشنهاد یا اجرا نشود.
2. نمونه‌های این گروه به تفکیک نوع پروفایل بررسی شوند: سازندگان، مشاوران املاک، کارشناسان و وکلا.
3. برای هر URL نمونه، Google-selected canonical مستقیماً از URL Inspection ثبت شود؛ URL منتخب نباید از روی حدس یا تطبیق غیرمستقیم تعیین شود.
4. محتوای هر URL فقط با Canonical منتخب تأییدشده مقایسه شود.
5. عملکرد ارگانیک نیز به تفکیک نوع پروفایل بررسی شود؛ آمار کلی `/account/` برای تصمیم درباره یک زیرگروه کافی نیست.
6. پس از تکمیل شواهد، سیاست ایندکس جداگانه برای هر نوع پروفایل به تیم ارائه شود.

**وضعیت بررسی در 2026-12-24:** الگوی غالب نمونه 1,000تایی مشخص شده و یک URL با خروجی مستقیم GSC تأیید شده است. علت انتخاب Canonical در کل گروه، سهم هر نوع پروفایل و سیاست نهایی ایندکس همچنان نیازمند بررسی است.
