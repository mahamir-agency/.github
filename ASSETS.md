# Licenses, fonts, brand assets and release signatures

This page is the single policy for every repository owned by [@mahamir-agency](https://github.com/mahamir-agency). A repository's own `LICENSE` or `NOTICE` file wins when it adds stricter terms.

## 1. Code licenses

| Project type | License |
| --- | --- |
| WordPress plugins (MahaLogin, Mahamir Translate) | GPL-2.0-or-later |
| Desktop apps and tooling (MahaKey, MahamirPower, MahamirPublisherCore) | Apache-2.0 |
| Profile, overview and this `.github` repository | Apache-2.0 |

Every repository has its own `LICENSE` file. The license covers the source code and documentation in that repository.

## 2. Fonts

- **IranYekan is a commercial font and is not redistributed.** No Mahamir repository stores IranYekan or any other licensed font binary (`.woff`, `.woff2`, `.ttf`, `.otf`, `.eot`).
- Our websites load IranYekan from their own server under the font license they hold. Open-source plugins and CSS never bundle font files; they use the site's loaded font and otherwise fall back to the system font.
- Before adding any font or third-party asset: confirm that its license allows redistribution, copy the license text to `NOTICE` or `NOTICES`, and keep the original copyright notice.
- Third-party components already listed in the `NOTICE` files of MahaKey (TinyASR, Silero VAD, Rust, Kotlin, Android components) keep their own licenses.

## 3. Brand assets (name, logo, trademark)

- The **Mahamir** name, logo mark and visual identity are brand assets of Mahamir Agency. The code license does not grant rights to the brand.
- Forks and modified copies must replace the Mahamir logo (for example `mahalogin/assets/mahamir-logo.png`) and remove the Mahamir name from the product name and credits. The original logo may stay only in unmodified copies that identify themselves as the original project.
- The trademark application is in progress. Do not use the ® symbol and do not state that the mark is registered.
- No trademark license is granted, except the right to refer to Mahamir's own releases by name.

## 4. Release signature standard

1. Every release is built from its tagged commit (`vMAJOR.MINOR.PATCH`) with the build script in `tools/` and attached to a GitHub Release. A published tag is never moved and an uploaded asset is never replaced; a change gets a new version.
2. Every release attaches a `SHA256SUMS.txt` file (lowercase hex, two spaces, file name) for all release assets.
   - Linux / macOS: `sha256sum -c SHA256SUMS.txt`
   - Windows PowerShell: `Get-FileHash .\MahaLogin-1.3.0.zip -Algorithm SHA256`
3. When a distribution needs a digital signature, the standard is a detached ASCII-armored signature over the release ZIP and over `SHA256SUMS.txt` (`<asset>.asc`, `SHA256SUMS.txt.asc`). The public key and its fingerprint must be published in `keys/` of this repository before the first signed release and listed in this file. A release without `.asc` files is a checksum-verified release, not a signed release.
4. Never publish a release asset without a checksum. Never commit a private signing key.

## 5. Public and private work

- Public repositories hold reusable, non-client work only: MahaKey, MahamirPower, MahamirPublisherCore, Mahamir Translate, MahaLogin, the profile, the overview and this `.github` repository.
- Client and site-specific work for mahamir.com (theme and page code, Mahamir Digital Store, Mahamir Magazine, Mahamir Archive Chrome, home stories), personal projects, scrapers and research data are not published.
- No secrets in any repository: API keys, OAuth client secrets, SMS keys, access tokens, processor tokens, cookies, customer data or site databases. Keep secrets in `wp-config.php` constants (`MAHALOGIN_GOOGLE_SECRET`, `MAHALOGIN_SMS_KEY`) or environment variables outside the repository.

## 6. Reporting a licensing problem

If you believe a file in a Mahamir repository contains content that should not be there, report it privately through the repository's **Security → Report a vulnerability** link, or email [mahamiragency@gmail.com](mailto:mahamiragency@gmail.com). We will remove the file or add the correct attribution.

---

<div dir="rtl" lang="fa">

## خلاصهٔ فارسی

- **مجوز کد:** افزونه‌های وردپرس (مهالاگین و مهامیر ترجمه) با GPL-2.0-or-later؛ ابزارهای دسکتاپ و بقیهٔ مخزن‌ها Apache-2.0 هستند. فایل `LICENSE` هر مخزن معیار است.
- **فونت‌ها:** فونت ایران‌یکان تجاری است و در هیچ مخزنی قرار ندارد. سایت‌ها آن را از سرور خودشان بارگذاری می‌کنند؛ پروژه‌های متن‌باز فایل فونت را همراه ندارند و از فونت سایت (یا فونت پیش‌فرض سیستم) استفاده می‌کنند. پیش از افزودن هر فونت یا دارایی دیگر، مجوز توزیع آن را در `NOTICE` ثبت کنید.
- **برند:** نام و لوگوی مهامیر دارایی برند است و مشمول مجوز کد نیست. کپی‌های تغییر‌یافته باید لوگو و نام را عوض کنند. ثبت علامت تجاری در جریان است؛ از ® استفاده نمی‌کنیم.
- **استاندارد امضای انتشارها:** هر انتشار از کامیت تگ‌شده و با اسکریپت `tools/` ساخته می‌شود و فایل `SHA256SUMS.txt` دارد. اگر امضای دیجیتال لازم باشد، امضای جداگانه (`.asc`) روی فایل ZIP و `SHA256SUMS.txt` ساخته می‌شود و کلید عمومی و اثر انگشت آن پیش از انتشار در پوشهٔ `keys/` همین مخزن و در همین صفحه ثبت می‌شود. تگ منتشرشده جابه‌جا نمی‌شود و فایل انتشار جایگزین نمی‌شود.
- **عمومی و خصوصی:** فقط کارهای قابل‌استفادهٔ غیرمشتری منتشر می‌شود. کارهای اختصاصی سایت مهامیر، پروژه‌های شخصی و داده‌های پژوهشی منتشر نمی‌شوند. هیچ کلید، توکن، کوکی، اطلاعات مشتری یا پایگاه داده‌ای در مخزن‌ها نیست.
- **گزارش مشکل مجوز:** از بخش **Security → Report a vulnerability** همان مخزن یا ایمیل [mahamiragency@gmail.com](mailto:mahamiragency@gmail.com) اطلاع دهید.

</div>
