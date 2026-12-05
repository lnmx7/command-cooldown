# Command Cooldown Helper

> A ready function that stops a member from repeating any command before the time you set passes, and returns the seconds left. Protects your bot from spam and lowers its load.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/command-cooldown)

**Language:** JavaScript  
`Discord` `discord.js` `Cooldown` `Rate Limit` `Anti-Spam` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `cooldown.js` file next to `index.js`
2. In `interactionCreate` before running the command: `const left = checkCooldown(i.user.id, i.commandName, 5); if (left) return i.reply({ content: 'Wait ' + left + 's', ephemeral: true });`
3. Import it with `const { checkCooldown } = require('./cooldown');` then start with {{Run command}}

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `cooldown.js` بجانب `index.js`
2. في `interactionCreate` قبل تنفيذ الأمر: `const left = checkCooldown(i.user.id, i.commandName, 5); if (left) return i.reply({ content: 'انتظر ' + left + ' ثانية', ephemeral: true });`
3. استورد الدالة بـ `const { checkCooldown } = require('./cooldown');` ثم شغّل {{أمر التشغيل}}

## 💻 Code

See [`cooldown.js`](cooldown.js).

## 📝 بالعربي

**كود كول داون للأوامر (Cooldown)**

دالة جاهزة تمنع العضو من تكرار أي أمر قبل مرور مدة تحددها، وترجع الثواني المتبقية. تحمي بوتك من السبام وتخفف الضغط عليه.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/command-cooldown/releases)
