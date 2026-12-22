<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# تجوال المجلدات

**اجتياز شجرة أدلة**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تسرد الحزمة كل ما تحت دليل بكل عمق، وتنسخ الأشجار كاملة.

## الميزات

- لكل مدخل مساره ونوعه وعمقه
- نسخ شجرة كاملة من الملفات والأدلة
- لا تتبع الروابط الرمزية، فلا توقع حلقة روابط الاجتياز
- رفض نسخ الشجرة إلى داخل نفسها

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add walkdir
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `تجوال_المجلدات.اجتياز` | `walkdir.walk` | الاجتياز والنسخ |

## ملاحظات

- تكتمل القائمة قبل إعادتها، فالاجتياز ليس تدريجيا.
- يتوقف النسخ بخطأ إذا صادف رابطا رمزيا.

## الترخيص

[MIT](LICENSE)

</div>
