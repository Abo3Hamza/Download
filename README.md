# 🚀 Modern Apps Store Platform

منصة ويب عصرية وديناميكية لعرض وتحميل تطبيقات الأندرويد وبرامج الكمبيوتر، مبنية بأحدث تقنيات الويب القياسية لضمان السرعة والأداء العالي.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Store-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://abo3hamza.github.io/Download/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 🌟 نبذة عن المشروع (About)
هذا المشروع عبارة عن **متجر تطبيقات متكامل (App Store Portfolio)** يعتمد على هيكلية البيانات الديناميكية. بدلاً من تصميم صفحة لكل تطبيق يدوياً، يعتمد المتجر على ملف بيانات مركزي (`apps.json`) لتوليد وعرض مئات التطبيقات تلقائياً بصفحات تفاصيل مخصصة، مما يجعل إدارته وتحديثه في غاية السهولة.

> **🔗 [اضغط هنا لتجربة الموقع مباشرة (Live Demo)](https://abo3hamza.github.io/Download/)**

---

## ✨ المميزات الرئيسية (Key Features)

### 1. ⚡ نظام ديناميكي بالكامل (Fully Dynamic)
* **مصدر بيانات واحد:** يتم جلب جميع بيانات التطبيقات (الصور، الوصف، الروابط، المميزات) من ملف `JSON` واحد.
* **صفحات ذكية:** ملف `HTML` واحد فقط يقوم بتغيير محتواه تلقائياً بناءً على التطبيق الذي اختاره المستخدم.

### 2. 🔍 بحث وتصنيف متطور (Search & Filtering)
* **بحث فوري:** نتائج البحث تظهر لحظياً أثناء الكتابة دون إعادة تحميل الصفحة.
* **فلترة ذكية:** إمكانية فرز التطبيقات حسب النظام (Android / Desktop) بضغطة زر.
* **روابط مخصصة:** دعم الروابط المباشرة لكل تطبيق (مثل `?id=app-name`) لسهولة المشاركة.

### 3. 📱 تصميم متجاوب وعصري (UI/UX)
* **Dark Mode:** تصميم داكن مريح للعين مع تأثيرات زجاجية (Glassmorphism).
* **Animations:** حركات انسيابية عند ظهور الكروت والتنقل بين الصفحات.
* **عارض صور تفاعلي:** سلايدر (Slider) لعرض لقطات الشاشة مع دعم التنقل باللمس.

---

## 📂 هيكلية المشروع (Structure)

```text
├── 📄 index.html          # الصفحة الرئيسية للمتجر
├── 📄 apps.json           # قاعدة البيانات (ملف التكوين)
├── 📁 css/                # ملفات التنسيق
├── 📁 js/                 # ملفات الجافاسكريبت
└── 📁 html/               # قوالب صفحات التفاصيل
```

## ⚙️ كيفية إضافة تطبيق جديد (How to add an app)
لا تحتاج لكتابة أي كود HTML جديد! فقط أضف كائن (Object) جديد في ملف apps.json:

```JSON
{
  "name": "App Name",
  "type": "android or desktop",
  "description": "وصف التطبيق هنا...",
  "downloadLink": "link-to-file",
  "screenshotsCount": 3,
  "primaryColor": "# ثيم صفحه التحميل",
  "features": [
    {
      "icon": "fa-solid fa-star",
      "title": "ميزة 1",
      "desc": "وصف الميزة"
    }
  ]
}
```

سيقوم المتجر تلقائياً بإنشاء كارت التطبيق، وإضافته للبحث، وإنشاء صفحة التحميل الخاصة به.

## 👤 المطور (Developer)
- تم التطوير بواسطة أحمد رمضان.
- جميع الحقوق محفوظة © 2026.
