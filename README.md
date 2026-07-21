# سامانه آزمون آنلاین — Online Exam System

پروژه درس مهندسی نرم‌افزار | ساخته‌شده با FastAPI + SQLite + Jinja2

---

## 🚀 راه‌اندازی سریع

```bash
# ۱. نصب وابستگی‌ها
pip install -r requirements.txt

# ۲. اجرای سرور
uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# یا با اسکریپت آماده:
bash run.sh
```

سپس مرورگر را باز کنید: **http://localhost:8000**

---

## 🔑 اطلاعات ورود پیش‌فرض

| نقش | نام کاربری | رمز عبور |
|-----|-----------|---------|
| مدیر سیستم | `admin` | `admin123` |
| استاد | `teacher1` | `teacher123` |
| دانشجو | `student1` | `student123` |

---

## 📁 ساختار پروژه

```
exam_system/
├── main.py              ← اپلیکیشن اصلی FastAPI
├── database.py          ← تنظیمات SQLAlchemy
├── models.py            ← مدل‌های پایگاه داده
├── requirements.txt     ← وابستگی‌ها
├── run.sh               ← اسکریپت راه‌اندازی
├── static/
│   ├── css/
│   │   ├── main.css     ← استایل Dark Modern Minimal
│   │   └── ultra.css    ← استایل‌های تکمیلی صفحات جدیدتر
│   └── js/
│       ├── main.js      ← جاوااسکریپت تعاملی
│       └── ultra.js     ← منطق تکمیلی (تایمر آزمون و ...)
├── templates/
│   ├── base.html                  ← قالب پایه با sidebar
│   ├── index.html                 ← صفحه اصلی
│   ├── login.html                 ← صفحه ورود
│   ├── register.html              ← صفحه ثبت‌نام
│   ├── profile.html                ← پروفایل کاربر
│   ├── dashboard_student.html
│   ├── dashboard_teacher.html
│   ├── dashboard_admin.html
│   ├── exam_create.html
│   ├── exam_edit.html
│   ├── exam_questions.html
│   ├── exam_take.html             ← با تایمر و auto-save
│   ├── exam_closed.html
│   ├── exam_results_teacher.html
│   ├── grade_descriptive.html     ← تصحیح سوالات تشریحی توسط استاد
│   ├── result_view.html           ← با انیمیشن score ring
│   ├── appeals.html                ← اعتراض به نمره
│   ├── transcript.html            ← کارنامه با نمودار
│   └── user_edit.html              ← ویرایش کاربر توسط مدیر
└── docs/
    ├── تحلیل_و_طراحی_سامانه_آزمون_آنلاین.docx  ← سند تحلیل و طراحی
    └── uml-diagrams-exam-system.html            ← نمودارهای UML (نسخه HTML)
```

---

## ✨ قابلیت‌ها

- 🔐 **احراز هویت** با session token و cookie
- 👥 **سه نقش**: مدیر / استاد / دانشجو
- 📝 **ایجاد آزمون** با سوالات تستی و تشریحی
- ⏱ **تایمر هوشمند** با ارسال خودکار پس از اتمام وقت
- 💾 **ذخیره خودکار** پاسخ‌ها در localStorage
- ✅ **تصحیح فوری** سوالات تستی
- 📊 **کارنامه** با نمودار روند نمرات
- 🎨 **تم Dark Modern Minimal** کاملاً فارسی
- 📱 **واکنش‌گرا** برای موبایل

---

## 📐 مستندات

مستندات کامل تحلیل و طراحی پروژه در پوشه‌ی `docs/` قرار دارند:

- **`تحلیل_و_طراحی_سامانه_آزمون_آنلاین.docx`** — سند تحلیل و طراحی سیستم: بازیگران، نیازمندی‌های عملکردی و غیرعملکردی، سناریوهای کاربرد، و نمودارهای UML (Use Case، کلاس، توالی، فعالیت).
- **`uml-diagrams-exam-system.html`** — نسخه‌ی تعاملی HTML نمودارهای UML (Use Case، Class، Sequence، State، Activity) برای مرور سریع در مرورگر.

