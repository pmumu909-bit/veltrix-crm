# 🚀 VELTRIX CRM — خطوات الرفع على Railway

---

## 📁 الملفات المطلوبة (كلها جاهزة)
- `app.py` ✅ (تم تعديل port)
- `database.py` ✅
- `i18n.py` ✅
- `veltrix.db` ✅
- `requirements.txt` ✅
- `Procfile` ✅
- `.gitignore` ✅

---

## الخطوة 1 — ارفع على GitHub

### أنشئ Repository جديد:
1. روح: https://github.com/new
2. اسم الـ repo: `veltrix-crm`
3. اختار **Private** (عشان فيه بيانات admin)
4. اضغط **Create repository**

### ارفع الملفات من جهازك:
افتح **CMD** أو **Terminal** جوا فولدر المشروع وشغّل:

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/veltrix-crm.git
git push -u origin main
```
> ⚠️ غيّر `USERNAME` باسم حسابك على GitHub

---

## الخطوة 2 — ارفع على Railway

1. روح: https://railway.app
2. سجّل دخول بـ **GitHub**
3. اضغط **New Project**
4. اختار **Deploy from GitHub repo**
5. اختار `veltrix-crm`
6. Railway هيبدأ الـ deploy تلقائياً ✅

### إضافة رابط عام:
1. افتح المشروع في Railway
2. اضغط على الـ service
3. اذهب لـ **Settings** → **Networking**
4. اضغط **Generate Domain**
5. هتاخد رابط زي: `https://veltrix-crm-production.up.railway.app`

---

## بيانات الدخول للوحة التحكم
- **الرابط:** `https://YOUR-DOMAIN.up.railway.app/admin`
- **البريد:** abdallah2k@gmail.com
- **كلمة المرور:** abdallah2k

---

## ⚠️ تنبيه مهم عن قاعدة البيانات
الـ `veltrix.db` محفوظ في الـ deploy الأول، لكن لو عملت redeploy جديد الداتا **ممكن تتمسح**.
للحفاظ على الداتا بشكل دائم، أضف **Volume** من Railway:
- Settings → Volumes → Add Volume → اختار `/app`

---

## تكلفة Railway
- **Hobby Plan:** $5/شهر (يكفي تماماً لمشروع صغير/متوسط)
- **Trial:** $5 مجاني عند التسجيل
