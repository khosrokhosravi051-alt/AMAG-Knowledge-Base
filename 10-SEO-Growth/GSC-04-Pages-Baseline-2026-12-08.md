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
