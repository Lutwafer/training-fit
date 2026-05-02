# FitCoach Pro — Production UI + Paywall

Готовый фронтенд-проект фитнес-приложения:
- Firebase Auth
- Firestore sync
- Premium Paywall
- DEMO PRO режим
- Калории, тренировки, вес
- Графики Chart.js
- PWA установка на телефон

## Запуск
Открой `index.html` локально или залей проект на GitHub Pages / Vercel.

## Firebase
1. Открой https://console.firebase.google.com/
2. Create project
3. Add app → Web
4. Скопируй `firebaseConfig`
5. Вставь в `js/config.js`
6. Authentication → Sign-in method → Email/Password → Enable
7. Firestore Database → Create database

## Firestore Rules для старта разработки
```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Paywall / оплата
В `js/config.js` вставь Stripe Payment Links:
```js
const STRIPE_PAYMENT_LINK_MONTHLY = "...";
const STRIPE_PAYMENT_LINK_YEARLY = "...";
```

Важно: настоящую выдачу PRO после оплаты нужно делать через backend/webhook.
В этом архиве есть DEMO PRO для теста UI и логики.

## Сборка в APK через Capacitor
```bash
npm init -y
npm install @capacitor/core @capacitor/cli
npx cap init FitCoachPro com.fitcoach.pro
npx cap add android
npx cap copy
npx cap open android
```
