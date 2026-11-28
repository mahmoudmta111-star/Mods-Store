# Mods Store

## الرفع على GitHub + Render
1. ارفع محتويات هذا المجلد (server.js, package.json, render.yaml, .gitignore, README.md, مجلد public) على GitHub. لا ترفع ملف .env أبداً.
2. في Render: New ← Web Service ← اختر المستودع. Start Command: `node server.js`
3. Environment في Render، أضف:
   - DISCORD_CLIENT_ID
   - DISCORD_CLIENT_SECRET (الجديد بعد Reset Secret)
   - BASE_URL = رابط موقعك على Render بدون / في الآخر
   - OWNER_DISCORD = dz.tr
   - SESSION_SECRET = نص طويل عشوائي
   - DISCORD_INVITE = رابط سيرفرك (اختياري)
4. في Discord Developer Portal ← OAuth2 ← Redirects أضف: `BASE_URL/auth/callback`

## التشغيل على جهازك
انسخ `.env.example` باسم `.env`، املأه، ثم `node server.js` (يلزم Node 18+).

## ملاحظة
Render المجاني يمسح مجلد data عند كل إعادة تشغيل. للحفظ الدائم أضف Disk وركّبه على `data`.

## الصلاحيات
- الأونر: كل شي، وحده يحذف ويعطي الرتب.
- مساعد الأونر: ينشر ويعطي رتب المطورين.
- المطورون (5 رتب): ينشرون فقط.
- أي عضو: تحميل وتفاعل بعد تسجيل الدخول.
