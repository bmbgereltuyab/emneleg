# Firebase тохируулах заавар (15 минут, үнэгүй)

## 1-р алхам — Firebase бүртгэл үүсгэх
1. https://console.firebase.google.com/ руу орно
2. Google акаунтаараа нэвтэрнэ
3. "Create a project" товчийг дарна
4. Төслийн нэр оруулна (жишээ: "emneleg-shingeniin-balance")
5. Google Analytics — "Continue" дарна (эсвэл унтрааж болно)
6. "Create project" дарна → хэдэн секунд хүлээнэ

## 2-р алхам — Web app нэмэх (тохиргоо авах)
1. Төслийн нүүр хуудсанд "</>" (Web) icon дарна
2. App nickname оруулна (жишээ: "emneleg")
3. "Register app" дарна
4. **Гарч ирэх код-г ХУУЛНА** — ингэж харагдана:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "emneleg-xxxx.firebaseapp.com",
  projectId: "emneleg-xxxx",
  storageBucket: "emneleg-xxxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123:web:abc123"
};
```

5. "Continue to console" дарна

## 3-р алхам — Firestore Database үүсгэх
1. Зүүн цэснээс "Build" → "Firestore Database" дарна
2. "Create database" дарна
3. **"Start in test mode"** сонгоно (туршилтын үед хялбар)
4. Байршил: "asia-east1" (Азийн сервер) сонгоно
5. "Enable" дарна

## 4-р алхам — HTML файлуудад тохиргоо оруулах
**patient.html** болон **dashboard.html** хоёуланд нь:

```javascript
// ЭНЭ ХЭСГИЙГ ОЛНО:
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  ...
};

// ДЭЭРХ 2-р АЛХАМД ХУУЛСАН КОДООРОО СОЛЬНО
```

## 5-р алхам — Файлуудаа байршуулах (hosting)
**Хамгийн хялбар арга — Firebase Hosting (үнэгүй):**

1. https://nodejs.org/ - Node.js суулгана
2. Terminal/Command Prompt нээнэ:
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# Public directory: . (цэг оруулна)
# Single-page app: No
firebase deploy
```
3. URL авна: https://emneleg-xxxx.web.app

**Эсвэл хялбараар — Netlify (drag & drop):**
1. https://netlify.com руу орно
2. Файлуудаа drag & drop хийнэ
3. URL автоматаар гарна

## Collections бүтэц (Firestore)

### patients collection:
```
{
  name: "Батаа Дорж",
  birthYear: 1952,
  room: "203-А"
}
```

### fluid_records collection:
```
{
  patientId: "abc123",
  date: "2025-04-08",
  time: "14:00",
  out_shed: 200,
  out_davs: 300,
  out_bur_b: 0,
  out_bur_z: 50,
  out_sharkh: 0,
  out_utga: 0,
  in_tsai: 150,
  in_hool: 200,
  in_suds: 500,
  totalOut: 550,
  totalIn: 850,
  balance: 300,
  temp: 36.8,
  savedAt: "2025-04-08T14:00:00.000Z"
}
```

## Хамгаалалт (production-д ашиглахад)
Firestore Rules хэсэгт дараах rule оруулна:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.time < timestamp.date(2025, 12, 31);
    }
  }
}
```

## Асуулт гарвал
Firebase documentation: https://firebase.google.com/docs/firestore
