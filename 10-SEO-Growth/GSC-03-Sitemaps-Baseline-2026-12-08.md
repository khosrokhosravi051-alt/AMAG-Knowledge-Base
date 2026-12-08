# Google Search Console — Sitemaps
## خط مبنای اولیه Sitemapها و RSSهای آماگ

- **تاریخ دریافت داده‌ها:** 2026-12-08
- **Property:** `https://amagestate.com/`
- **دامنه:** `amagestate.com`
- **منبع:** Google Search Console؛ بخش Indexing > Sitemaps
- **وضعیت:** Snapshot اولیه؛ داده‌های تاریخی، نه گزارش زنده.

---

## 1. نمای کلی

در گزارش Submitted sitemaps تعداد 18 ردیف مشاهده شد:
- 12 فایل XML Sitemap
- 6 فید RSS
- وضعیت هر 18 مورد: Success
- Discovered videos: صفر در تمام ردیف‌ها

Success نشان می‌دهد گوگل فایل/فید را با موفقیت دریافت و پردازش کرده است؛ این وضعیت به معنی ایندکس‌شدن تمام URLهای معرفی‌شده نیست.

---

## 2. فهرست RSSها

| URL | Type | Submitted | Last read | Discovered pages |
|---|---|---|---|---:|
| `/feed/all.xml` | RSS | Nov 6 | Dec 7 | 51 |
| `/feed/wiki.xml` | RSS | Nov 6 | Dec 7 | 51 |
| `/feed/talk.xml` | RSS | Nov 6 | Dec 8 | 51 |
| `/feed/legal.xml` | RSS | Nov 6 | Dec 6 | 51 |
| `/feed/place.xml` | RSS | Nov 4 | Dec 6 | 51 |
| `/feed/ask.xml` | RSS | Nov 4 | Dec 7 | 51 |

## 3. فهرست XML Sitemapها

| URL | Submitted | Last read | Discovered pages |
|---|---|---|---:|
| `/sitemap-wiki-1.xml` | Sep 3 | Dec 8 | 407 |
| `/sitemap-talk-1.xml` | Sep 3 | Dec 8 | 191 |
| `/sitemap-place-1.xml` | Sep 3 | Nov 29 | 140 |
| `/sitemap-legal-1.xml` | Sep 3 | Nov 29 | 36,852 |
| `/sitemap-expert-7.xml` | Sep 3 | Dec 7 | 19,327 |
| `/sitemap-expert-6.xml` | Sep 3 | Dec 7 | 50,000 |
| `/sitemap-expert-5.xml` | Sep 3 | Dec 7 | 50,000 |
| `/sitemap-expert-4.xml` | Sep 3 | Dec 7 | 50,000 |
| `/sitemap-expert-3.xml` | Sep 3 | Dec 7 | 50,000 |
| `/sitemap-expert-2.xml` | Sep 3 | Dec 8 | 50,000 |
| `/sitemap-expert-1.xml` | Sep 3 | Dec 7 | 50,000 |
| `/sitemap-ask-1.xml` | Sep 3 | Dec 7 | 35,885 |

---

## 4. برداشت‌های اولیه

- تمام 18 ردیف در زمان مشاهده وضعیت Success داشتند.
- هفت Sitemap مربوط به expert ثبت شده است؛ شش فایل هرکدام 50,000 URL و فایل هفتم 19,327 URL دارد.
- رسیدن شش فایل به 50,000 URL به‌تنهایی مشکل نیست؛ این مقدار سقف مجاز تعداد URL در یک Sitemap منفرد است. سقف استاندارد همچنین 50MB حجم فشرده‌نشده برای هر فایل است.
- تعداد Discovered pages به معنی تعداد URLهای Indexed نیست.
- نباید تعداد URLهای RSS و Sitemap را ساده با هم جمع کرد؛ ممکن است URLهای یکسان در چند منبع معرفی شده باشند.
- تفاوت Last read بین فایل‌ها به‌تنهایی نشانه خطا نیست؛ زمان بازخوانی می‌تواند متفاوت باشد.
- فهرست Submitted sitemaps این گزارش، تمام راه‌های کشف URL توسط گوگل را لزوماً نشان نمی‌دهد.

---

## 5. بررسی جزئیات sitemap-expert-6.xml

در صفحه جزئیات این Sitemap، داده‌های Page indexing با Last update برابر 2026-12-04 مشاهده شد:

| Reason | Source | Validation | Pages |
|---|---|---|---:|
| Alternate page with proper canonical tag | Website | Not Started | 25 |
| Excluded by ‘noindex’ tag | Website | Not Started | 20 |
| Server error (5xx) | Website | Not Started | 1 |
| Duplicate, Google chose different canonical than user | Google systems | Not Started | 3,489 |
| Crawled - currently not indexed | Google systems | Not Started | 27 |
| Discovered - currently not indexed | Google systems | Started | 13,712 |
| **جمع ردیف‌های نمایش‌داده‌شده** |  |  | **17,274** |

این جمع فقط مجموع وضعیت‌های عدم ایندکس نمایش‌داده‌شده در جزئیات گزارش است؛ نه تعداد کل URLهای Sitemap و نه تعداد کل صفحات ایندکس‌نشده سایت.

### بررسی Discovered - currently not indexed

- Affected pages: حدود 13.7K
- Validation status: Validation Started
- Started: 2026-10-10
- Last update: 2026-12-04
- جدول Examples: 1 تا 10 از حداکثر 1,000 نمونه
- هر 10 نمونه اول از مسیر `/account/{id}/` بودند.
- Last crawled برای هر 10 نمونه N/A بود.

این نمونه محدود نشان می‌دهد مسیر `/account/` در میان URLهای این دسته حضور دارد؛ اما برای نتیجه‌گیری درباره تمام 13,712 URL کافی نیست.

---

## 6. تفاوت Sitemap و RSS

| ویژگی | Sitemap | RSS |
|---|---|---|
| هدف اصلی | معرفی مجموعه‌ای از URLها | اطلاع‌رسانی درباره محتوای تازه یا به‌روزشده |
| پوشش معمول | گسترده‌تر | معمولاً محدودتر و جدیدمحور |
| کاربرد | کمک به کشف و شناخت URLها | کمک به کشف تغییرات اخیر |
| قالب | XML Sitemap | RSS XML |

وجود هم‌زمان Sitemap و RSS می‌تواند مکمل باشد و به‌خودی‌خود نشانه ارسال تکراری مشکل‌ساز نیست. با این حال، وجود هر دو، ایندکس‌شدن URLها را تضمین نمی‌کند.

---

## 7. موارد نیازمند پیگیری فنی

رفتار واقعی RSSهای آماگ هنوز بررسی نشده است. در زمان مناسب، این موارد باید با آزمایش عملی و پرس‌وجو از دولوپر مشخص شوند:

1. آیا فیدها با انتشار مقاله جدید به‌صورت خودکار و بلافاصله به‌روزرسانی می‌شوند؟
2. آیا WebSub برای اطلاع‌رسانی تغییرات فید پیاده‌سازی شده است؟
3. آیا فید فقط مطالب جدید را نگه می‌دارد یا مطالب به‌روزرسانی‌شده را نیز اضافه می‌کند؟
4. آیا محدودیت 51 موردی که در GSC برای هر RSS مشاهده شده، با پنجره نگهداری فید در سمت سایت مطابقت دارد؟
5. آیا URLهای جدید تا زمان بازخوانی بعدی گوگل در فید باقی می‌مانند؟

**روش پیشنهادی آزمایش:** پس از انتشار یک مطلب آزمایشی، زمان انتشار و زمان ظاهرشدن URL در RSS ثبت شود؛ سپس رفتار فید و زمان بازخوانی بعدی گوگل در GSC مقایسه شود. برای WebSub نیز وجود endpoint، Hub و سازوکار publish/subscribe باید از سمت پیاده‌سازی تأیید شود.

**وضعیت:** وجود 6 RSS و 12 Sitemap و داده‌های فعلی ثبت شده‌اند؛ سازوکار به‌روزرسانی RSS و WebSub هنوز تأیید نشده است.

---

## 8. نکات فنی مرجع

- هر فایل Sitemap منفرد می‌تواند حداکثر 50,000 URL و 50MB داده فشرده‌نشده داشته باشد.
- Success در گزارش Sitemap معادل Indexed نیست.
- Discovered pages معادل Indexed pages نیست.
- RSS و Sitemap راه‌های معرفی URL هستند؛ تصمیم نهایی خزش و ایندکس با سیستم‌های گوگل است.

**وضعیت سند:** Snapshot اولیه Sitemaps و RSS ثبت شد؛ ممیزی عمیق‌تر پس از بررسی نمونه URLها و آزمایش رفتار RSS انجام می‌شود.
