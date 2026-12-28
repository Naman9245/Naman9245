<h1 align="center">Namandeep Singh Virdi</h1>

<p align="center">
  <b>Full-stack and mobile developer</b><br>
  Flutter · React · Node.js · Python
</p>

<p align="center">
  <a href="mailto:nvirdi567@gmail.com"><img src="https://img.shields.io/badge/Email-nvirdi567%40gmail.com-A31545?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## About

I build and test complete products: Android apps in Flutter, web apps in React, and the
backends behind them in Node.js, Python and Supabase.

Most of my projects share the same hard parts: working offline and syncing later, staying
correct when several people use them at once, and making AI features check their answers
instead of guessing.

Third-year B.E. student in Computer Science &amp; Engineering at Sir M. Visvesvaraya Institute of
Technology, Bengaluru. Graduating in 2028.

---

## Selected work

### [Aura Fit AI](https://github.com/Naman9245/aura-fit-ai)
**Fitness and nutrition app for Indian meals.** `Flutter` `Kotlin` `Supabase` `PostgreSQL` `Gemini`

- **Offline first:** meals, workouts and steps are saved on the phone in SQLite and synced both ways with Supabase, under row-level security
- **Food search** over 875 Indian foods that handles typos and Hinglish
- **Meal logging with AI:** a Gemini function turns a typed or spoken meal into items matched against that food list
- **Workout plans** for a gym, dumbbells or no equipment, built from 115 exercises
- 600+ automated tests run in GitHub Actions on every pull request

Not on the Play Store yet.

### [Penny](https://github.com/Naman9245/penny)
**Money manager that logs UPI payments for you.** `Flutter` `Kotlin` `Supabase` `Gemini`

- **Reads payments on the phone** from bank SMS and payment-app notifications. The parser is checked against 156 sample messages and skips OTPs and offers
- **No double counting:** a payment reported by both the bank and the app is saved once
- **AI with limits:** every rupee figure is worked out on the phone. Gemini only judges and explains, with names and account numbers masked
- Daily budget, mood calendar, savings goals, and a chat in English, Hindi and Hinglish
- 800+ automated tests

### [ContextOS](https://github.com/Naman9245/context.os)
**Local AI assistant for college files and deadlines.** `Python` `FastAPI` `React` `TypeScript` `Tauri`

- **Sorts PDFs, Office files and scans** into semester, subject and type. Nothing moves until you approve it, and every move can be undone
- **TF-IDF classifier that learns from corrections:** on the 81 real files it was tuned on, it placed all 81 correctly, up from 6 with the old rules
- Finds deadlines, sends reminders, and takes chat and voice commands in English and Hinglish
- 870+ automated tests, run in CI on Windows and Linux

### [Liquid Sky](https://github.com/Naman9245/liquid-sky-aurora)
**QR table ordering and website for a Bengaluru restaurant.** `Node.js` `Express` `Socket.IO` `SQLite` `Gemini`

- **Live orders:** diners scan a table's QR code, and tickets reach the right kitchen station straight away
- **Built for weak Wi-Fi:** a double tap never places an order twice, and kitchen tablets replay what they missed from an append-only event log
- **Menu chatbot** that checks every dish it suggests against the 287-item menu
- Prices set by the server, GST invoices calculated in integer paise, and a menu in English, Hindi and Kannada
- 228 end-to-end checks

### [Whispers at Ravenhurst](https://github.com/Naman9245/whispers-at-ravenhurst)
**Real-time two-player deduction game.** `Node.js` `Socket.IO` `React` `Canvas 2D`

Two detectives race to solve the same murder from a mix of shared and private evidence.
Accusations are scored on the *reasoning* behind them, not just speed.

- **Server-authoritative anti-cheat:** the solution is never sent to a client until the reveal
- **Shared rules layer** imported by both client and server, so game logic can't diverge
- **Solvability validator:** every generated case is proven solvable before anyone plays it
- 11 server test suites run in GitHub Actions on every push

### [Bengaluru Rate Card](https://github.com/Naman9245/diagnostic-price-transparency)
**Medical test price comparison for Bengaluru.** `Python` `FastAPI` `Flutter`

Labs publish the same test under different names, so the hard part is matching them. The
matcher maps names onto 210 standard tests and **holds a price back** when it isn't sure, because
a wrong match on a medical price is worse than no match. The app is a prototype with made-up
demo data.

---

## Tech

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Mobile and web**
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Backend**
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

**Databases**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**AI/ML**
![Gemini API](https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Tools**
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
