# دليل المساهمة في TaskMaster

## بداية سريعة

1. Fork المستودع
2. أنشئ فرع للميزة: `git switch -c feature/amazing-feature`
3. التزم بتغييراتك: `git commit -m 'feat: add amazing feature'`
4. ادفع إلى الفرع: `git push origin feature/amazing-feature`
5. افتح Pull Request

## معايير كتابة الكود

- اتبع PSR-12
- اكتب اختبارات لكل ميزة جديدة
- استخدم Conventional Commits
- حدّث التوثيق عند الحاجة

## Conventional Commits

نستخدم Conventional Commits بصيغة:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

الأنواع:
- `feat`: ميزة جديدة
- `fix`: إصلاح خطأ
- `docs`: تغييرات توثيق
- `style`: تنسيق الكود
- `refactor`: إعادة هيكلة
- `test`: إضافة اختبارات
- `chore`: تغييرات في البناء

## Code Review

- على الأقل موافقة واحدة
- جميع الاختبارات يجب أن تمر
- Coverage >= 80%