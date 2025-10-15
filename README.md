# ДАЁШЬМОТ — лендинг для daeshmot.ru

Готовый одностраничный сайт для приёма заявок на подбор мотоциклов «в пути».

## Быстрый запуск (Vercel)
1. Загрузите этот проект в Vercel (Other → статический сайт).
2. Добавьте домены `daeshmot.ru` и `www.daeshmot.ru` в Settings → Domains.
3. У регистратора пропишите DNS:
```
A     daeshmot.ru      76.76.21.21
CNAME www              cname.vercel-dns.com.
```
4. SSL выпустится автоматически.

## Форма заявок
В `index.html` замените переменную `endpoint` на ваш Formspree endpoint или собственный webhook.

### Telegram (альтернатива Formspree)
Сделайте endpoint (например, в n8n / Make) и отправляйте заявку в вашего бота:
- BOT_TOKEN: от @BotFather
- chat_id: у @userinfobot
- HTTP-запрос:
```
POST https://api.telegram.org/bot<BOT_TOKEN>/sendMessage
body: { chat_id: "<chat_id>", text: "Новая заявка: " + JSON.stringify(data, null, 2) }
```

## Контакты на сайте
— Замените ссылки WhatsApp/Telegram в секции формы.  
— Обновите `telephone` в JSON‑LD.

## SEO
- Отредактируйте `<title>`/`<meta description>` под кампанию.
- Положите `og-cover.png` (1200×630) в корень.
- robots.txt и sitemap.xml включены.

## Локальный просмотр
Откройте `index.html` прямо в браузере или через любой статический сервер.
