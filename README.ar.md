[English](README.md) | العربية

<div dir="rtl">

# Invoices · الفواتير

نظام لإدارة الفواتير (لسه شغال عليه) مبني على قالب الأدمن Valex. موديول الأقسام (sections) خلص، وموديول الفواتير بدأ بجدوله وصفحاته.

## المميزات

- تسجيل الدخول (laravel/ui) وشكل لوحة تحكم مبني على قالب Valex.
- الأقسام: إضافة وتعديل ومسح الأقسام (الاسم، الوصف، اللي ضافه) مع validation للفورم.
- الفواتير: جدول فيه رقم الفاتورة، وتاريخها، وتاريخ الاستحقاق، والمنتج، والقسم، والخصم، ونسبة وقيمة الضريبة، والحالة، والملاحظات، والمستخدم (مع soft deletes)؛ وصفحة الفواتير بدأت.
- لسه فاضل: تكملة موديول الفواتير (الإضافة، والتعديل، والمدفوعات، والتقارير).

## التقنيات المستخدمة

- **التقنيات:** Laravel 10 · PHP 8.1 · laravel/ui · Blade · Bootstrap (Valex template) · MySQL
- **الـ Pattern:** MVC (Controllers في Laravel + صفحات Blade)
- **أهم الجداول:** `users`, `sections`, `invoices`

## التشغيل على جهازك

المطلوب: PHP، وComposer، وMySQL، وNode.js.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

اعمل داتابيز MySQL وحط اسمها وبيانات الدخول بتاعتها في مفاتيح `DB_*` في `.env`، وبعدها:

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

وبعدها افتح http://127.0.0.1:8000.

</div>
