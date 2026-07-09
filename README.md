# TaskMaster 📋

<div align="center">

**تطبيق إدارة مهام متكامل مبني باستخدام Laravel**

[![Laravel](https://img.shields.io/badge/Laravel-10.x-red.svg)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2-purple.svg)](https://php.net)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

[الميزات](#-الميزات) • [التثبيت](#-التثبيت) • [الاستخدام](#-الاستخدام) • [المساهمة](#-المساهمة)

</div>

---

## 🌟 نظرة عامة

TaskMaster هو تطبيق ويب حديث لإدارة المهام الشخصية والفرقية، مبني باستخدام Laravel 10. يوفر واجهة سهلة الاستخدام مع ميزات متقدمة لتنظيم مهامك وزيادة إنتاجيتك.

## ✨ الميزات

### 🔐 نظام المصادقة
- ✅ تسجيل مستخدمين جدد
- ✅ تسجيل الدخول والخروج
- ✅ استعادة كلمة المرور
- ✅ التحقق من البريد الإلكتروني

### 📋 إدارة المهام
- ✅ إنشاء مهام جديدة
- ✅ تعديل وحذف المهام
- ✅ تصنيف المهام حسب الحالة (pending, in_progress, completed)
- ✅ تحديد أولوية المهام (low, medium, high)
- ✅ إضافة تاريخ استحقاق
- ✅ البحث والتصفية

### 🏷️ التصنيفات
- ✅ إنشاء تصنيفات مخصصة
- ✅ ألوان مخصصة لكل تصنيف
- ✅ تنظيم المهام في تصنيفات

### 📊 لوحة التحكم
- ✅ إحصائيات شاملة
- ✅ معدل الإنجاز
- ✅ رسوم بيانية
- ✅ المهام المتأخرة

### 🔌 RESTful API
- ✅ واجهة برمجية كاملة
- ✅ مصادقة API باستخدام Sanctum
- ✅ توثيق API

### 🎨 واجهة المستخدم
- ✅ تصميم حديث ومتجاوب
- ✅ وضع داكن (Dark Mode)
- ✅ تجربة مستخدم سلسة

## 🚀 التثبيت

### المتطلبات

قبل البدء، تأكد من تثبيت:

- PHP >= 8.2
- Composer >= 2.0
- Node.js >= 18.x
- npm >= 9.x
- MySQL >= 8.0 أو PostgreSQL >= 14

### خطوات التثبيت

```bash
# استنساخ المستودع
git clone https://github.com/username/taskmaster.git
cd taskmaster

# تثبيت الاعتمادات
composer install
npm install

# إعداد البيئة
cp .env.example .env
php artisan key:generate

# إعداد قاعدة البيانات
# عدّل ملف .env بإعدادات قاعدة البيانات الخاصة بك
php artisan migrate

# تشغيل التطبيق
php artisan serve
```

## الاستخدام

افتح المتصفح على: http://localhost:8000

## التطوير

```bash
# تشغيل الاختبارات
php artisan test

# بناء الأصول
npm run dev
```

## الترخيص

MIT License