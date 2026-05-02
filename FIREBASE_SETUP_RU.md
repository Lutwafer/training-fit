# Пошаговая настройка Firebase

## 1. Создай проект
Зайди на https://console.firebase.google.com/
Нажми `Create project`.

## 2. Добавь Web App
Нажми значок `</>`.
Назови приложение `FitCoach Pro`.
Скопируй объект `firebaseConfig`.

## 3. Вставь config
Открой `js/config.js` и замени значения `PASTE_...`.

## 4. Включи регистрацию
Authentication → Sign-in method → Email/Password → Enable.

## 5. Включи базу
Firestore Database → Create database.
Для теста можно начать в test mode, но для продажи поставь rules из README.

## 6. Проверка
Открой сайт, зарегистрируйся, добавь еду/тренировку.
В Firestore должна появиться коллекция `users`.
