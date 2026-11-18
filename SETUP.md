# Sola: запуск для всех (проект sol1rti)

Ключи Firebase и твой Gmail (lehasaj5@gmail.com) уже вписаны в Sola-standalone.html.

## 1. Firebase (console.firebase.google.com → sol1rti)
1. Authentication → Sign-in method: включи **Google** и **Email/Password**.
2. Authentication → Settings → Authorized domains: добавь домен, где будет лежать сайт.
3. Firestore Database → Create database (production mode) → вкладка Rules → вставь правила ниже → Publish.
4. На свой Google-аккаунт включи двухэтапную аутентификацию (myaccount.google.com/security). Это твой «код для проверки»: отсек автора защищён именно твоим входом.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function ok() { return request.auth != null && request.auth.token.email_verified == true; }
    function ownerEmail() { return request.auth.token.email == 'lehasaj5@gmail.com' && request.auth.token.firebase.sign_in_provider == 'google.com'; }
    function owner() { return ok() && ownerEmail(); }
    function hasB(uid) { return exists(/databases/$(database)/documents/badges/$(uid)); }
    function bd(uid) { return get(/databases/$(database)/documents/badges/$(uid)).data; }
    function free() { return !hasB(request.auth.uid) || bd(request.auth.uid).get('bn', false) != true; }
    function unmuted() { return !hasB(request.auth.uid) || bd(request.auth.uid).get('mu', 0) < request.time.toMillis(); }
    function blockedMe(o) { return exists(/databases/$(database)/documents/blocks/$(o + '_' + request.auth.uid)); }
    function other(p) { return p[0] == request.auth.uid ? p[1] : p[0]; }
    function grp(g) { return get(/databases/$(database)/documents/groups/$(g)).data; }
    function sane(d) { return d.t is string && d.t.size() <= 500 && d.ts <= request.time.toMillis() + 120000; }

    match /profiles/{uid} {
      allow read: if ok();
      allow write: if ok() && free() && request.auth.uid == uid
        && request.resource.data.ev == true
        && request.resource.data.ep == request.auth.token.firebase.sign_in_provider
        && request.resource.data.ed == request.auth.token.email.split('@')[1]
        && request.resource.data.get('ow', false) == ownerEmail()
        && request.resource.data.u.matches('^[a-z0-9_]{3,16}$');
    }
    match /{c}/{uid} {
      allow read: if ok() && c in ['vids','likes','views','saves','follows','removed','badges','presence'];
      allow write: if ok() && free() && request.auth.uid == uid && c in ['likes','views','saves','follows','presence'];
    }
    match /vids/{uid} {
      allow write: if owner() || (ok() && free() && unmuted() && request.auth.uid == uid && request.resource.data.l.size() <= 400);
    }
    match /removed/{id} { allow write: if owner(); }
    match /badges/{uid} { allow write: if owner(); }
    match /comments/{id} {
      allow read: if ok();
      allow create: if ok() && free() && request.resource.data.u == request.auth.uid
        && sane(request.resource.data) && !blockedMe(request.resource.data.vu);
      allow delete: if ok() && (resource.data.u == request.auth.uid || owner());
    }
    match /chats/{id} {
      allow read: if ok() && request.auth.uid in resource.data.p;
      allow create: if ok() && free() && request.resource.data.u == request.auth.uid
        && request.auth.uid in request.resource.data.p && sane(request.resource.data)
        && (
          (!('g' in request.resource.data) && request.resource.data.p.size() == 2 && !blockedMe(other(request.resource.data.p)))
          ||
          (('g' in request.resource.data) && request.auth.uid in grp(request.resource.data.g).m
            && request.resource.data.p == grp(request.resource.data.g).m)
        );
      allow delete: if ok() && (resource.data.u == request.auth.uid || owner());
    }
    match /groups/{id} {
      allow read: if ok() && request.auth.uid in resource.data.m;
      allow create: if ok() && free() && request.resource.data.by == request.auth.uid
        && request.auth.uid in request.resource.data.m && request.resource.data.m.size() <= 12
        && request.resource.data.name.size() <= 30;
      allow update, delete: if ok() && resource.data.by == request.auth.uid;
    }
    match /reads/{id} {
      allow write: if ok() && free() && id.matches(request.auth.uid + '_.*') && request.resource.data.r == request.auth.uid;
      allow read: if ok() && (resource.data.p == request.auth.uid || resource.data.r == request.auth.uid);
    }
    match /blocks/{id} {
      allow read: if ok() && resource.data.a == request.auth.uid;
      allow create, update: if ok() && request.resource.data.a == request.auth.uid
        && id == request.auth.uid + '_' + request.resource.data.b;
      allow delete: if ok() && resource.data.a == request.auth.uid;
    }
    match /typing/{id} {
      allow write: if ok() && id.matches(request.auth.uid + '_.*');
      allow read: if ok() && id.matches('.*_' + request.auth.uid);
    }
    match /visits/{id} {
      allow create, update: if ok() && free() && request.resource.data.v == request.auth.uid
        && id == request.resource.data.t + '_' + request.auth.uid;
      allow read: if ok() && resource.data.t == request.auth.uid;
    }
    match /fcm/{uid} { allow read, write: if ok() && request.auth.uid == uid; }
    match /reports/{id} {
      allow create, update: if ok() && free() && request.resource.data.u == request.auth.uid;
      allow read, delete: if owner();
    }
    match /meta/{x} {
      allow read: if ok();
      allow write: if false;
    }
  }
}
```


## 2. Cloudinary (видео до 100 МБ, бесплатно, без карты)
Settings → Upload → Upload presets → Add → Signing mode **Unsigned**. Впиши в начало файла `CLOUD.name` и `CLOUD.preset`.

## 3. Выложи сайт (чтобы заходили все)
Вариант А, Netlify Drop: переименуй Sola-standalone.html в `index.html`, перетащи на app.netlify.com/drop. Получишь ссылку.
Вариант Б, Firebase Hosting: `npm i -g firebase-tools`, `firebase login`, `firebase init hosting` (public = папка с index.html), `firebase deploy`. Ссылка вида sol1rti.web.app, этот домен уже разрешён для входа.

## Как устроена защита
- Кнопка «Отсек автора» видна только твоему Gmail, но настоящая защита на сервере: правила Firestore пускают к жалобам, скрытию видео и значкам только токен с твоей подтверждённой почтой.
- Профиль нельзя подделать: правила сверяют «подтверждён», способ входа и домен почты с токеном Google.
- Каждый пишет только в свои документы лайков, просмотров и подписок, поэтому накрутить чужие нельзя.

## Ограничения
- Возраст и регион вводятся/определяются на устройстве, сервер их не проверяет.
- Лимиты бесплатного Firebase: 50 000 чтений в день. Для сотен пользователей хватит.
- Скрытые видео остаются в Cloudinary, удаляй вручную в их панели.

## Новое: вход по письму и APK
1. Firebase → Authentication → Sign-in method → Email/Password → включи **оба** переключателя: Email/Password и **Email link (passwordless sign-in)**. Без второго «Регистрация» и «Код из письма» не заработают.
2. На GitHub загрузи в одну папку все 5 файлов: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
3. APK: открой pwabuilder.com, вставь ссылку на свой сайт, нажми Start → Package for stores → Android. Скачай пакет. Используй именно PWABuilder, а не обычные «WebView-обёртки»: Google блокирует вход из обычного WebView.

## Обновление: что нового в правилах
Правила выше заменяют старые (вставь целиком и нажми Publish). Что они добавляют:
- владелец может удалять чужие видео насовсем (без этого «Удалить» в отсеке только скрывает видео);
- мут (временный запрет публиковать) и бан проверяются на сервере;
- чаты только между друзьями (взаимная подписка);
- ответы и лайки комментариев.
Если Firebase покажет ошибку в правилах, пришли скриншот.

## Про Cloudinary
- Файлы видео остаются в Cloudinary даже после удаления из Sola: ссылка пропадает, но место занято. Удаляй вручную в Media Library. Автоудаление требует секретного ключа и сервера.
- Для плавного воспроизведения Sola просит у Cloudinary сжатую H.264-версию (1080p или 2K). Это тратит кредиты Cloudinary. Если версия не готова, играет оригинал.

## Новое в этой версии
- Правила обновлены: добавлена коллекция `presence` (значок «в сети»). Вставь правила заново и нажми Publish.
- Описания через Gemini: в Sola → «Дополнительные настройки» (или Настройки профиля) вставь бесплатный ключ с aistudio.google.com/app/apikey. Он хранится только на этом устройстве, у каждого человека свой.
- Публикация идёт в фоне: видео начинает загружаться, пока ты ещё его редактируешь, поэтому после «Опубликовать» всё готово почти сразу.

## Версия 4: что нужно знать
**Правила Firestore.** Выше полный обновлённый набор (чёрный список, «печатает…», гости профиля, push-токены, чаты с любыми людьми). Вставь целиком и нажми Publish.

**Ключ Gemini.** Встроенный ключ из приложения виден всем, кто откроет код сайта. Защити его в Google Cloud: console.cloud.google.com → APIs & Services → Credentials → твой ключ → Application restrictions: HTTP referrers → добавь `https://sol1rt11.github.io/*`; API restrictions: Generative Language API; в Quotas поставь небольшой лимит. Если ключ показывали в чате или переписке, лучше создай новый. Ключ, который человек вставил сам в настройках, имеет приоритет.

**Автономный режим (PWA).** Каркас приложения (`index.html`, манифест, иконки) кэшируется service worker. Без сети оно откроется, но данные и видео требуют интернета. Кнопка «Очистить кэш видео» есть в настройках профиля.

**Push-уведомления (FCM).**
1. Firebase → Project settings → Cloud Messaging → Web Push certificates → Generate key pair. Скопируй ключ (VAPID) и впиши в начале файла в константу `VAPID`.
2. Загрузи в корень сайта файл `firebase-messaging-sw.js`.
3. В «Настройки» нажми «Уведомления»: токен сохранится в `fcm/{uid}`.
4. Без сервера уведомления приходят, только пока приложение открыто или свёрнуто. Чтобы push приходили при закрытом приложении, нужна Cloud Function (тариф Blaze). Пример для сообщений:
```
const {onDocumentCreated} = require('firebase-functions/v2/firestore');
const admin = require('firebase-admin'); admin.initializeApp();
exports.onChat = onDocumentCreated('chats/{id}', async (e) => {
  const m = e.data.data(), to = m.p.find(x => x !== m.u);
  const t = await admin.firestore().doc('fcm/' + to).get();
  if (!t.exists) return;
  await admin.messaging().send({token: t.data().t, notification: {title: 'Новое сообщение', body: m.vid ? 'Видео' : m.t}});
});
```

## Безопасность: что сделать СЕЙЧАС
Код сайта (HTML и JavaScript) всегда виден любому, кто откроет его в браузере, это нельзя запретить ни на каком сайте. Защита строится не на скрытии кода, а на правилах сервера. Поэтому важно, чтобы правила выше были опубликованы. Если в Firestore стоял «тестовый режим» или старые мягкие правила, любой вошедший человек мог писать что угодно, в том числе сделать себя «Автором».

1. **Опубликуй правила выше** (Firestore → Rules → Publish). В них звание «Автор» подтверждается сервером: флаг `ow` в профиле принимается только если токен Google принадлежит `lehasaj5@gmail.com`. Подделать его в браузере нельзя. Админ-действия (значки, мут, бан, удаление, жалобы) разрешены только твоей почте через вход Google.
2. **Почисть базу.** Firestore → удали документ `meta/creator`. Проверь коллекции `badges`, `removed`, `reports`: если там есть записи, которых ты не создавал, удали их. Authentication → Users: посмотри незнакомых.
3. **Твой аккаунт Google единственный ключ.** Включи на `lehasaj5@gmail.com` двухэтапную проверку и ключ доступа (passkey), никому не давай доступ к Firebase-проекту. Если украдут этот аккаунт, украдут и отсек автора. Абсолютной защиты от всех не бывает, но с этим шагом остаётся только взлом самого Google-аккаунта.
4. **App Check** (блокирует запросы не из твоего сайта). Firebase → App Check → Apps → твой веб-приложение → reCAPTCHA v3 (бесплатно): создай ключ на google.com/recaptcha/admin, добавь домен `sol1rt11.github.io`, вставь ключ в консоль App Check и впиши «Site key» в константу `APPCHECK_KEY` в начале index.html. Потом в App Check → Cloud Firestore → Enforce.
5. **Ключ Gemini виден всем**, раз он встроен в код. Ограничь: Google Cloud Console → Credentials → ключ → HTTP referrers `https://sol1rt11.github.io/*` и только API «Generative Language»; поставь малую квоту. Если ключ светился в переписке, выпусти новый.
6. **Cloudinary можно «забить» мусором**, потому что неподписанный пресет доступен всем. Минимум: в пресете `chulslink` ограничь форматы (mp4, mov, webm, jpg, png, webp, wav, mp3), включи уведомления о квоте (Settings → Notifications). Надёжно: подписанные загрузки через Cloud Function (нужен тариф Blaze). Функция проверяет вход и считает лимит на человека, потом в пресете убери Unsigned, а адрес функции впиши в `SIGN_URL`.
```
const {onRequest} = require('firebase-functions/v2/https');
const admin = require('firebase-admin'); admin.initializeApp();
const cloudinary = require('cloudinary').v2;
const KEY = 'ТВОЙ_API_KEY', SECRET = 'ТВОЙ_API_SECRET';
exports.sign = onRequest({cors: true}, async (req, res) => {
  try {
    const tok = (req.get('Authorization') || '').replace('Bearer ', '');
    const u = await admin.auth().verifyIdToken(tok);
    if (!u.email_verified) return res.status(403).end();
    const ref = admin.firestore().doc('upl/' + u.uid), now = Date.now(), s = await ref.get();
    let d = s.exists ? s.data() : {n: 0, t: now};
    if (now - d.t > 3600e3) d = {n: 0, t: now};
    if (d.n >= 30) return res.status(429).end();
    await ref.set({n: d.n + 1, t: d.t});
    const timestamp = Math.round(now / 1000), folder = 'sola/' + u.uid;
    const signature = cloudinary.utils.api_sign_request({timestamp, folder}, SECRET);
    res.json({signature, timestamp, folder, api_key: KEY});
  } catch (e) { res.status(401).end(); }
});
```
7. Не публикуй `SETUP.md` и секреты в репозитории: в GitHub лежит только сайт.

## Новое в этой версии
- Группы: Активность → ＋ → «Создать группу» (до 12 человек, любые люди).
- «Просмотрено 35 мин назад» / «Отправлено …» в списке чатов и под последним сообщением; ☀ N рядом с именем, если вы переписываетесь несколько дней подряд.
- Правила стали строже: длины текстов, формат ника, подтверждение звания «Автор».
