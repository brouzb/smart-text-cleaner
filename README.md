<div dir="rtl">

# پاکساز هوشمند متن

![پاکساز هوشمند متن](./icons/og-card.png)

ابزار وب سبک، رایگان و بدون نیاز به سرور برای پاکسازی و یکدست‌سازی متن‌های فارسی و انگلیسی. کل پردازش داخل مرورگر انجام می‌شود، هیچ متنی به سرور فرستاده نمی‌شود و پس از اولین باز شدن، به‌صورت آفلاین نیز کار می‌کند.

نسخه‌ی آنلاین: [پس از فعال‌سازی، لینک GitHub Pages خود را اینجا بگذارید](https://brouzb.github.io/smart-text-cleaner/)

## امکانات کلیدی

- طراحی بر پایه‌ی سیستم Google Material Design 3 با تم روشن و تاریک و فونت «وزیرمتن»
- بهینه‌سازی‌شده برای موبایل (نوار عملیات ثابت در پایین صفحه) و لپ‌تاپ (چیدمان دو ستونه)
- قابلیت نصب روی اندروید، آیفون و دسکتاپ به‌عنوان اپلیکیشن وب پیش‌رونده (PWA) و اجرای آفلاین
- ابزارهای پاکسازی: حذف اعداد (فارسی، انگلیسی و عربی)، حذف فارسی، حذف انگلیسی، حذف علائم، حذف ایموجی، حذف لینک‌ها و منشن‌ها و هشتگ‌ها
- ابزارهای یکدست‌سازی: اصلاح حروف عربی (`ي` و `ك` و `ة`) به فارسی، حذف فاصله‌ها و خطوط خالی، تبدیل اعداد به فارسی یا انگلیسی، حذف خط‌های تکراری و حذف اعراب
- تنظیمات هوشمند قابل ذخیره: حفظ خط‌بندی پاراگراف‌ها، حفظ نیم‌فاصله هنگام پاکسازی علائم و حذف دقیق علائم چسبیده به کلمات انگلیسی
- بازگردانی و انجام مجدد تا ۵۰ مرحله با میانبرهای کیبورد، ذخیره‌ی خودکار پیش‌نویس و دانلود مستقیم خروجی به‌صورت فایل متنی

## راه‌اندازی رایگان روی GitHub Pages

1. در حساب گیتهاب خود یک مخزن عمومی تازه بسازید.
2. همه‌ی فایل‌های این بسته (`index.html`، `manifest.json`، `sw.js`، `.nojekyll`، `README.md`، `LICENSE` و پوشه‌ی `icons`) را در شاخه‌ی `main` بارگذاری کنید.
3. در تنظیمات مخزن، وارد بخش «Settings» و سپس «Pages» شوید.
4. در قسمت «Build and deployment»، منبع را روی `Deploy from a branch` قرار دهید، شاخه‌ی `main` و پوشه‌ی `/ (root)` را انتخاب کنید و «Save» را بزنید.
5. پس از حدود یک دقیقه لینک سایت فعال می‌شود و در مرورگر موبایل با گزینه‌ی «نصب برنامه» یا «Add to Home Screen» قابل نصب است.

## میانبرهای کیبورد در دسکتاپ

- کپی سریع نتیجه: `Ctrl + Shift + C`
- بازگردانی آخرین تغییر: `Ctrl + Z`
- انجام مجدد: `Ctrl + Y`

</div>

---

# Smart Text Cleaner (Persian & English)

A lightweight, privacy-first, 100% client-side web utility for cleaning and normalizing Persian and English text. Built with Google Material Design 3 principles, the Vazirmatn typeface, responsive mobile/desktop layouts, and offline PWA support.

Live Demo: [Add your GitHub Pages URL here](https://brouzb.github.io/smart-text-cleaner/)

## Features

- **Material Design 3 UI:** Light and dark themes, Vazirmatn typography, adaptive sticky mobile action bar, and two-column desktop workspace.
- **PWA & Offline Ready:** Installable on Android, iOS, Windows, and macOS via `manifest.json` and `sw.js`.
- **Cleaning Tools (6):**
  - Remove digits (Latin, Persian, Arabic-Indic).
  - Remove Persian/Arabic text or Latin text (with smart attached-punctuation & URL stripping).
  - Remove punctuation while optionally preserving Persian ZWNJ (نیم‌فاصله).
  - Remove modern Unicode emojis, flags, and keycaps.
  - Remove URLs, emails, `@mentions`, and `#hashtags`.
- **Normalization & Structure Tools (6):**
  - Normalize Arabic letters (`ي`, `ك`, `ة`, `أ`, `إ`), kashida, and invisible characters to standard Persian.
  - Collapse extra spaces and empty lines (respecting the line-break toggle).
  - Convert digits to Persian (`۰-۹`) or Latin (`0-9`).
  - Remove duplicate lines while preserving original order.
  - Strip Arabic/Persian diacritics (اعراب).
- **Productivity:** 50-step Undo/Redo, instant Snackbar undo, auto RTL/LTR detection, `.txt` export, keyboard shortcuts, and automatic local draft saving.

## Deploy on GitHub Pages

1. Create a public GitHub repository and upload all files from this folder to the `main` branch.
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. Your PWA will be live at `https://brouzb.github.io/smart-text-cleaner/`.

## License

Released under the [MIT License](./LICENSE).
