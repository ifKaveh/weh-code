# wehcode
# wehcode

[English](#english) | [فارسی](#فارسی)

---

## English

A bash-compatible terminal for Android. It runs entirely on your device, with no server and no internet connection needed.

### Features

- Bash-style shell: pipes, redirects, variables, globs, loops, functions, aliases
- Built-in virtual filesystem that is saved between sessions
- Built-in `nano` editor and Tab completion
- Command history and an extra key row (Tab, Ctrl+C, `|`, `>`, `&`, `~` and more)
- Username chosen on first launch and remembered afterwards

### Install

1. Open the **Releases** page of this repository.
2. Download the latest `weh-code.apk`.
3. Open it on your phone and allow installation from unknown sources if asked.

### Usage

- On first launch, choose a username. It stays the same on every launch.
- Type `help` to list the available commands.
- `logout` clears the username and the virtual files, then asks for a new username.
- **Reset** restores the virtual filesystem to its initial state.

### Build

The APK is built automatically by GitHub Actions on every push to `main`. The build uses Capacitor and produces a debug-signed APK, which is attached to a new release.

### Notes

- This is a self-contained shell environment, not a full Linux system.
- Network commands such as `ping`, `curl` and `nmap` only work against the built-in `demo.local` host.
- Files live inside the app and are removed if you uninstall it.

---

<div dir="rtl">

## فارسی

یک ترمینال سازگار با bash برای اندروید. کاملاً روی خود گوشی اجرا میشه و نه سرور لازم داره و نه اینترنت.

### امکانات

- شل شبیه bash: پایپ، ریدایرکت، متغیر، glob، حلقه، تابع و alias
- فایل‌سیستم مجازی داخلی که بین دفعه‌های اجرا ذخیره میشه
- ویرایشگر `nano` داخلی و تکمیل خودکار با Tab
- تاریخچه‌ی دستورها و یه ردیف کلید اضافه (Tab، Ctrl+C، `|`، `>`، `&`، `~` و غیره)
- یوزرنیم بار اول انتخاب میشه و همیشه همون می‌مونه

### نصب

1. بخش **Releases** همین ریپو رو باز کن.
2. آخرین فایل `weh-code.apk` رو دانلود کن.
3. روی گوشی بازش کن و اگه خواست، نصب از منابع ناشناس رو اجازه بده.

### نحوه‌ی استفاده

- بار اول یه یوزرنیم انتخاب کن. توی همه‌ی اجراهای بعدی همین می‌مونه.
- با دستور `help` فهرست دستورها رو ببین.
- دستور `logout` یوزرنیم و فایل‌های مجازی رو پاک می‌کنه و دوباره یوزرنیم جدید می‌پرسه.
- دکمه‌ی **Reset** فایل‌سیستم مجازی رو به حالت اولیه برمی‌گردونه.

### بیلد

با هر push روی برنچ `main`، فایل APK به صورت خودکار با GitHub Actions ساخته میشه. بیلد با Capacitor انجام میشه و یه APK با امضای debug درست می‌کنه که به یه release جدید اضافه میشه.

### نکته‌ها

- این یه محیط شل مستقله و یه سیستم لینوکس کامل نیست.
- دستورهای شبکه مثل `ping` و `curl` و `nmap` فقط روی هاست داخلی `demo.local` کار می‌کنن.
- فایل‌ها داخل خود اپ ذخیره میشن و با حذف اپ پاک میشن.

</div>