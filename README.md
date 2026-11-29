# MASQUE Config Generator

**[باز کردن ابزار / Live tool](https://azad-y.github.io/Masque-Generator/)** · [فارسی](#فارسی) · [English](#english)

## فارسی

<div dir="rtl">

ابزاری تک‌صفحه‌ای که کانفیگ WARP MASQUE می‌سازد. نصب و build لازم ندارد.

**کلاینت‌ها:** v2rayN، Throne، OneXray، v2rayNG، Happ، Streisand، MahsaNG، Shadowrocket، Hiddify (جدیدتر از 5.5.5)، Clash (Mihomo)

### استفاده

1. یک کلید بسازید، یا فایل JSON ساخته‌شده با [usque](https://github.com/Diniboy1123/usque) را وارد کنید.
2. کلاینت و تنظیمات را انتخاب کنید. مقادیر پیش‌فرض معمولاً کافی است.
3. خروجی را کپی یا دانلود و در کلاینت وارد کنید.
4. برای تست، `https://cloudflare.com/cdn-cgi/trace` را از طریق پروکسی باز کنید و دنبال `warp=on` بگردید.

### یافتن اندپوینت سالم

در فهرست اندپوینت «اسکن» را انتخاب کنید، خروجی را در کلاینت وارد کنید و تست تأخیر بگیرید. اندپوینت‌های سالم را در «اندپوینت دلخواه» وارد کنید.

### رفع مشکل

- **ساخت کلید خطا می‌دهد (1015):** چند دقیقه صبر کنید یا از Manual option استفاده کنید.
- **H3 وصل نمی‌شود:** ترنسپورت را روی H2 بگذارید.
- **خطای Mask:** گزینه Fragment masking را خاموش کنید.
- **اندپوینت بسته است:** اندپوینت، پورت یا SNI دیگری را امتحان کنید.
- **MahsaNG وصل نمی‌شود:** موقتاً Skip certificate check را روشن کنید. در این حالت اتصال قابل شنود است.

### امنیت

- کلید از APIهای عمومی شخص ثالث ساخته می‌شود و گرداننده آن‌ها می‌تواند کلید را ببیند. برای کنترل کامل از usque استفاده کنید.
- اندپوینت‌های شخص ثالث به‌طور پیش‌فرض خاموش‌اند.
- پروکسی‌ها فقط روی همین دستگاه (`127.0.0.1`) در دسترس‌اند.
- کلید خصوصی و کانفیگ‌ها را منتشر نکنید.

</div>

## English

A single-page tool that builds WARP MASQUE configs. No install or build step.

**Clients:** v2rayN, Throne, OneXray, v2rayNG, Happ, Streisand, MahsaNG, Shadowrocket, Hiddify (newer than 5.5.5), Clash (Mihomo)

### Usage

1. Generate a key, or import a JSON file made with [usque](https://github.com/Diniboy1123/usque).
2. Choose a client and settings. The defaults usually work.
3. Copy or download the output and import it into your client.
4. To test, open `https://cloudflare.com/cdn-cgi/trace` through the proxy and look for `warp=on`.

### Finding a working endpoint

Choose **Scan** in the endpoint list, import the output and run the client's latency test. Paste the endpoints that respond into **Custom endpoint**.

### Troubleshooting

- **Key generation fails (1015):** wait a few minutes or use the Manual option.
- **H3 does not connect:** switch the transport to H2.
- **`Mask` error:** turn Fragment masking off.
- **Endpoint blocked:** try another endpoint, port or SNI.
- **MahsaNG cannot connect:** turn Skip certificate check on temporarily. The connection can then be intercepted.

### Security

- Keys come from third-party public APIs, whose operators can see them. Use usque for full control.
- Third-party endpoints are off by default.
- Proxies listen on this device only (`127.0.0.1`).
- Do not publish your private key or configs.

## License

[MIT](LICENSE). Based on the [original project](https://github.com/DarknessShade/Masque-Generator).
