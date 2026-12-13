<p align="center">
  <a href="./README.md"><img src="./.github/assets/lang-en.svg" alt="English" height="42"></a>
  &nbsp;&nbsp;
  <a href="./README.fa.md"><img src="./.github/assets/lang-fa-active.svg" alt="به فارسی" height="42"></a>
</p>

<div dir="rtl">

# MK-Edge-Tunnel

MK-Edge-Tunnel یک پنل پروکسی برای Cloudflare Workers و Cloudflare Pages بر پایه EdgeTunnel (`2.1.20261124194656`) است. کل منطق پروکسی، ساخت سابسکریپشن، پل تلگرام و پنل مدیریت داخل یک فایل `_worker.js` قرار دارد و صفحات HTML رابط کاربری هم داخل همان فایل جاسازی شده‌اند تا در حالت Worker مستقل نیازی به Pages جداگانه نباشد.

## امکانات و بخش‌های پروژه

ورکر از پروتکل‌های VLESS، Trojan و Shadowsocks روی بستر WebSocket (به همراه 0-RTT با `ed=2560`)، gRPC (در حالت‌های `gun` و `multi`) و XHTTP (با پشتیبانی از `xPaddingObfsMode` و `xmux`) پشتیبانی می‌کند. در بخش TLS و تنظیمات ضد فیلترینگ، پنل مدیریت امکاناتی مانند ECH (تنظیم DNS و SNI اختصاصی در `ECHConfig`)، TLS Fragment (حالت‌های `Shadowrocket` و `Happ`)، انتخاب Fingerprint، مقدار ALPN و پروفایل‌های FinalMask به همراه Cipher Suites برای اپراتورهای `irancell`، `rightel`، `other` و `custom` دارد.

در بخش مسیر خروجی، ترافیک می‌تواند مستقیم برقرار شود، روی `PROXYIP` بیفتد یا از طریق پروکسی‌های `socks5`، `http`، `https`، `turn` و `sstp` (با قوانین `GO2SOCKS5` و پشتیبانی از Chain Proxy روی نودها) عبور کند. خروجی سابسکریپشن در مسیر `/sub` هم به‌صورت محلی از لیست آی‌پی‌های تمیز KV ساخته می‌شود و هم با اتصال به `SUBAPI` برای کلاینت‌های Base64، Clash/Mihomo، Sing-box، Surge، Quantumult X و Loon تبدیل می‌شود.

بخش مدیریت شامل صفحه ورود فارسی (`/login`) با رمز `ADMIN` و داشبورد انگلیسی (`/admin`) است. در داشبورد می‌توانید مصرف درخواست‌های Workers و Pages را ببینید، سلامت پروکسی‌ها را تست کنید، لیست آی‌پی‌های `ADD.txt` را ویرایش کنید، اطلاع‌رسانی تلگرام را تنظیم کنید و نسخه فعلی `_worker.js`، `CHANGELOG` و فایل `MK-Pages/MK-Pages.zip` را مستقیما از [مخزن پروژه](https://github.com/meytiii/mk-edge-tunnel) بررسی و دریافت کنید.

## ساختار فایل‌ها

| مسیر | توضیح |
| :--- | :--- |
| `_worker.js` | فایل اصلی Worker همراه با صفحات HTML جاسازی‌شده، `locations` و `ADD.txt` پیش‌فرض. |
| `index.html`, `login/`, `admin/`, `noADMIN/`, `noKV/` | صفحات استاتیک پنل هنگام استفاده از Cloudflare Pages و `ASSETS`. |
| `wrangler.toml` | تنظیمات دیپلوی Worker (`name = "mk-edge-tunnel"` و `compatibility_date = "2025-11-04"`). |
| `Pages-Deploy/` | پوشه آماده برای انتشار روی Cloudflare Pages (بدون فایل `wrangler.toml` مخصوص Worker). |
| `MK-Pages/MK-Pages.zip` | فایل فشرده آماده برای آپلود در Pages و لینک دانلود بخش بروزرسانی در پنل. |
| `deploy-worker.ps1`, `deploy-pages.ps1` | اسکریپت‌های PowerShell برای انتشار سریع با Wrangler. |
| `DEPLOY-BOTH-FA.md` | راهنمای فارسی انتشار هم‌زمان روی Workers و Pages. |

## پیش‌نیازها

برای نگهداری تنظیمات پنل (`config.json`، `ADD.txt`، `cf.json`، `tg.json` و `log.json`) به یک حساب Cloudflare و یک KV Namespace نیاز دارید. برای انتشار از خط فرمان، Node.js را نصب کنید و یک بار با دستور زیر وارد حساب Cloudflare شوید:

</div>

```powershell
npx wrangler login
```

<div dir="rtl">

## انتشار روی Cloudflare Workers

۱. فایل `wrangler.toml` را باز کنید، بخش `[[kv_namespaces]]` را از حالت کامنت خارج کنید و شناسه ۳۲ کاراکتری KV Namespace خود را در `id` قرار دهید:

</div>

```toml
name = "mk-edge-tunnel"
main = "_worker.js"
compatibility_date = "2025-11-04"
keep_vars = true

[[kv_namespaces]]
binding = "KV"
id = "YOUR_32_CHAR_KV_NAMESPACE_ID"
```

<div dir="rtl">

۲. از ریشه پروژه در PowerShell اسکریپت زیر را اجرا کنید:

</div>

```powershell
.\deploy-worker.ps1
```

<div dir="rtl">

یا دستور Wrangler را مستقیما بزنید:

</div>

```powershell
npx wrangler deploy --config .\wrangler.toml
```

<div dir="rtl">

۳. در پنل Cloudflare Workers، از بخش Settings > Variables and Secrets متغیر `ADMIN` (رمز ورود به پنل) را تعریف کنید و مطمئن شوید binding مربوط به `KV` متصل است.

اسکریپت `deploy-worker.ps1` پیش از شروع دیپلوی بررسی می‌کند که `[[kv_namespaces]]`، مقدار `binding = "KV"` و یک `id` هگز ۳۲ کاراکتری در `wrangler.toml` ثبت شده باشد. اگر هم‌زمان از Pages هم استفاده می‌کنید و می‌خواهید تنظیمات هر دو مشترک بماند، هر دو را به یک KV Namespace ID واحد وصل کنید و رمز `ADMIN` یکسانی بگذارید.

## انتشار روی Cloudflare Pages

سرویس Pages فایل‌های استاتیک را سرو می‌کند و `_worker.js` را از طریق Functions اجرا می‌کند. چون فایل `wrangler.toml` ریشه مخصوص Worker است، دستور Pages را از داخل `Pages-Deploy` اجرا کنید، نه از ریشه پروژه.

از ریشه پروژه در PowerShell:

</div>

```powershell
.\deploy-pages.ps1
```

<div dir="rtl">

یا به‌صورت دستی از داخل پوشه `Pages-Deploy`:

</div>

```powershell
cd Pages-Deploy
npx wrangler pages deploy . --project-name mk-edge-tunnel
```

<div dir="rtl">

روش دیگر این است که فایل `MK-Pages/MK-Pages.zip` را مستقیما در داشبورد Cloudflare Pages (بخش Create application > Pages > Upload assets) آپلود کنید. پس از ساخت پروژه، در بخش Settings > Functions > KV namespace bindings یک binding با نام `KV` اضافه کنید، در Settings > Variables and Secrets متغیر `ADMIN` را ثبت کنید و Compatibility Date را روی `2025-11-04` بگذارید.

اگر پروژه Pages را با نامی غیر از `mk-edge-tunnel` ساخته‌اید، در صورت نیاز می‌توانید متغیر `PAGES_URL` را در تنظیمات Worker روی آدرس پروژه Pages خودتان (مثلا `https://your-project.pages.dev`) قرار دهید.

## بایندینگ‌ها و متغیرهای محیطی

### موارد ضروری برای اجرای پنل

| نام | نوع | کاربرد |
| :--- | :--- | :--- |
| `KV` | بایندینگ KV | ذخیره فایل‌های `config.json`، `ADD.txt`، `cf.json`، `tg.json` و `log.json`. در صورت نبودن، صفحه `/noKV` نمایش داده می‌شود. |
| `ADMIN` | متغیر / Secret | رمز ورود به `/login` و `/admin`. در صورت نبودن، صفحه `/noADMIN` باز می‌شود. متغیرهای `admin`، `PASSWORD`، `password`، `pswd`، `TOKEN`، `KEY`، `UUID` و `uuid` هم به‌عنوان جایگزین بررسی می‌شوند. |

### تنظیمات اختیاری

| نام | پیش‌فرض | توضیح |
| :--- | :--- | :--- |
| `UUID` | ساخته شده از `ADMIN` و `KEY` | مقدار دلخواه UUIDv4 (نام `uuid` هم پذیرفته می‌شود). |
| `KEY` | مقدار پیش‌فرض داخلی | کلید ساخت کوکی احراز هویت، کلید راه‌اندازی پل تلگرام و فعال‌سازی مسیر کوتاه `/{KEY}` برای دریافت سابسکریپشن (در صورت تغییر دادن `KEY`). |
| `HOST` | دامنه درخواست | فهرست دامنه‌های دلخواه (با کاما یا خط جدید جدا شوند) برای لینک نودها و سابسکریپشن. |
| `PATH` | `/` | مسیر پایه برای اتصالات WebSocket، XHTTP و gRPC. |
| `PROXYIP` | انتخاب خودکار | آی‌پی یا فهرست آی‌پی‌های پروکسی پشتیبان هنگام خطا در اتصال مستقیم. |
| `GO2SOCKS5` | لیست پیش‌فرض داخلی | دامنه‌های اضافی برای عبور از پروکسی خروجی تنظیم‌شده. |
| `URL` | `nginx` | پاسخ پوششی برای مسیرهای غیرپنل و غیراصلی (`nginx`، `1101` یا آدرس `https://` برای ریورس‌پروکسی). |
| `PAGES_URL` | `https://mk-edge-tunnel.pages.dev` | آدرس Pages جایگزین برای فایل‌های جانبی در حالت Worker مستقل (آدرس قدیمی `edt-pages.github.io` نادیده گرفته می‌شود). |
| `PRELOAD_RACE_DIAL` | `false` | با مقدار `1` یا `true`، پیش‌بارگذاری DoH برای رکوردهای A/AAAA در اتصال اول فعال می‌شود. |
| `TCP_CONCURRENT_DIAL` | `2` (روی China Mobile برابر `1`) | تعداد اتصال هم‌زمان مستقیم TCP (حداقل `1`). |
| `PROXY_CONCURRENT_DIAL` | `1` | تعداد اتصال هم‌زمان به پروکسی خروجی (حداقل `1`). |
| `BEST_SUB` | `false` | با مقدار `1` یا `true` امکان استفاده به‌عنوان تولیدکننده سابسکریپشن بهینه فعال می‌شود. |
| `DEBUG` | `false` | با مقدار `1` یا `true` لاگ‌های دیباگ فعال می‌شوند. |
| `OFF_LOG` | `false` | با مقدار `1` یا `true` ذخیره لاگ درخواست‌ها در `log.json` داخل KV متوقف می‌شود. |

## مسیرها و اندپوینت‌ها

| مسیر | عملکرد |
| :--- | :--- |
| `/` | در درخواست‌های معمولی GET/HEAD صفحه اصلی را نمایش می‌دهد؛ درخواست‌های WebSocket و POST پروکسی را پردازش می‌کند و با پارامتر `?bridge=` پل تلگرام را اجرا می‌کند. |
| `/login` | صفحه ورود فارسی و احراز هویت پنل. |
| `/admin` | داشبورد مدیریت انگلیسی (نیازمند کوکی معتبر `auth`). |
| `/sub` | خروجی سابسکریپشن (`/sub?token=...` با تشخیص خودکار کلاینت یا پارامترهای `b64`، `clash`، `sb`/`singbox`، `surge`، `quanx`، `loon` و `target=...`). |
| `/{KEY}` | در صورت تنظیم `KEY` اختصاصی، مستقیم به `/sub` همراه با توکن هدایت می‌شود. |
| `/api/v1/session`, `/api/v1/ws` | مسیرهای پل پروکسی تلگرام. |
| `/cdn-cgi/trace` | نمایش اطلاعات اتصال لبه کلودفلر برای درخواست فعلی. |
| `/version` | برگرداندن نسخه عددی Worker در صورت ارسال `uuid` منطبق. |
| `/noADMIN`, `/noKV` | صفحات خطای راهنما هنگام تنظیم نشدن `ADMIN` یا `KV`. |

## بروزرسانی نسخه فعلی

در بخش `/admin`، روی نشانگر نسخه در بالای صفحه بزنید تا نسخه فعلی `_worker.js` با شاخه `main` روی گیت‌هاب مقایسه شود. از همان پنجره می‌توانید `CHANGELOG` را بخوانید، کد `_worker.js` جدید را کپی کنید یا بسته `MK-Pages/MK-Pages.zip` را دانلود کنید. برای حفظ تنظیمات قبلی، هنگام بروزرسانی مقدار `KV` و رمز `ADMIN` را تغییر ندهید.

## مجوز انتشار

این پروژه تحت مجوز GNU General Public License v2.0 منتشر شده است. متن کامل مجوز در فایل [LICENSE](./LICENSE) موجود است.

</div>
