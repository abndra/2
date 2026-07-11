# 2

ملفات سيرفر واتساب الجاهزة للرفع على GitHub ثم Railway.

## Railway Variables

ضع هذه القيم في Railway > Variables:

```env
SERVICE_TOKEN=نفس التوكن الذي تحفظه في لوحة تيسير
GROQ_API_KEY=اختياري إذا تريد ردود AI
BOT_NAME=2
SYSTEM_PROMPT=أنت 2، وكيل واتساب ذكي لمتجر فيلورا. أجب بالعربية بوضوح، لا تخترع معلومات غير موجودة، وحوّل للمالك عند الحاجة.
GROQ_MODEL=llama-3.3-70b-versatile
```

## التشغيل

1. ارفع كل الملفات كما هي إلى GitHub.
2. اربط المستودع مع Railway.
3. تأكد أن Start command هو `npm start`.
4. بعد النشر انسخ رابط Railway وضعه في لوحة تيسير مع نفس `SERVICE_TOKEN`.
5. اضغط فحص الحالة / تحديث QR ثم امسح الباركود من واتساب.

## Endpoints

- `GET /status` يعرض الحالة والـ QR.
- `POST /send` يرسل رسالة واتساب.
- `POST /restart` يعيد تشغيل جلسة واتساب.
- `POST /logout` يفصل واتساب لإظهار QR جديد.

كل الطلبات المحمية تستخدم:

```http
Authorization: Bearer SERVICE_TOKEN
```
