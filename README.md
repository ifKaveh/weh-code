# wehcode

[English](#english) | [فارسی](#فارسی)

---

## English

Two Android terminal apps built from the same project.

| | **wehcode** | **wehcode pro** |
|---|---|---|
| Real Linux mode | Alpine Linux via proot | Alpine Linux via root chroot |
| Root needed | No | Yes (rooted phone, e.g. Magisk) |
| Safe for your phone | Yes, stays inside the app | Has full root power, use with care |
| Raw network tools (nmap, tcpdump) | Limited | Full |
| SD card access | No | Yes, at `/mnt/sdcard` |
| Educational mode | Yes | Yes |

### Modes

On every launch, after choosing your username, you pick a mode:

- **Educational:** a built-in simulated bash-style shell. Fast, offline, nothing to download.
- **Real Linux:** a real Alpine Linux system. Set up once on first run (base system bundled, tools downloaded once), then kept on the device. Install anything with `apk add`.

### Install

1. Open the **Releases** page and download `wehcode.apk` or `wehcode-pro.apk`.
2. Open it on your phone and allow installation from unknown sources if asked.

Requirements: 64-bit ARM phone, Android 8+, about 300 MB free space, internet on the first Real Linux run. wehcode pro also needs a rooted phone.

### Usage

- Choose a username on first launch. It is remembered.
- **Mode** returns to the mode picker, **Reset** reinstalls the Real Linux system.
- Educational mode: `logout` clears the username and the virtual files.
- Real Linux: `wehcode-setup` retries the tool download.

### Warnings (wehcode pro)

- In wehcode pro, `/sdcard` is mounted inside Linux. Commands like `rm -rf` can delete real files.
- Rooting a phone can void the warranty and break banking apps.
- The app does not root your phone.

### Build

GitHub Actions builds both APKs on every push to `main` and attaches them to a release.

---

<div dir="rtl">

## فارسی

دو اپ ترمینال اندروید که از یه پروژه ساخته میشن.

| | **wehcode** | **wehcode pro** |
|---|---|---|
| حالت لینوکس واقعی | Alpine Linux با proot | Alpine Linux با chroot و روت |
| نیاز به روت | ندارد | دارد (گوشی روت‌شده، مثلاً با Magisk) |
| امن برای گوشی | بله، داخل خود اپ می‌ماند | قدرت کامل روت دارد، با احتیاط استفاده کن |
| ابزارهای شبکه (nmap، tcpdump) | محدود | کامل |
| دسترسی به حافظه‌ی گوشی | ندارد | دارد، در `/mnt/sdcard` |
| حالت آموزشی | دارد | دارد |

### حالت‌ها

هر بار که اپ رو باز می‌کنی، بعد از انتخاب یوزرنیم، یه حالت انتخاب می‌کنی:

- **Educational:** یه شل شبیه‌سازی‌شده‌ی داخلی. سریع، آفلاین و بدون دانلود.
- **Real Linux:** یه سیستم Alpine Linux واقعی. بار اول آماده میشه (سیستم پایه داخل اپ هست و ابزارها یه بار دانلود میشن) و بعد روی گوشی می‌مونه. با `apk add` هر ابزاری نصب می‌کنی.

### نصب

1. بخش **Releases** رو باز کن و `wehcode.apk` یا `wehcode-pro.apk` رو دانلود کن.
2. روی گوشی بازش کن و اگه خواست، نصب از منابع ناشناس رو اجازه بده.

نیازها: گوشی ۶۴بیتی ARM، اندروید ۸ به بالا، حدود ۳۰۰ مگابایت فضای خالی و اینترنت برای بار اولِ Real Linux. wehcode pro گوشی روت‌شده هم می‌خواد.

### نحوه‌ی استفاده

- بار اول یه یوزرنیم انتخاب کن. همیشه می‌مونه.
- دکمه‌ی **Mode** برمی‌گردونه به انتخاب حالت و **Reset** سیستم Real Linux رو دوباره نصب می‌کنه.
- توی حالت Educational دستور `logout` یوزرنیم و فایل‌های مجازی رو پاک می‌کنه.
- توی Real Linux دستور `wehcode-setup` دانلود ابزارها رو دوباره امتحان می‌کنه.

### هشدارها (wehcode pro)

- توی wehcode pro حافظه‌ی `/sdcard` داخل لینوکس وصله. دستورهایی مثل `rm -rf` می‌تونن فایل‌های واقعی گوشی رو پاک کنن.
- روت کردن گوشی ممکنه گارانتی رو باطل کنه و اپ‌های بانکی رو از کار بندازه.
- خود اپ گوشی رو روت نمی‌کنه.

### بیلد

با هر push روی برنچ `main`، GitHub Actions هر دو APK رو می‌سازه و به Release اضافه می‌کنه.

</div>