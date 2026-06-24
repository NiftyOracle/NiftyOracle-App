# NiftyOracle — Algorithmic Nifty 50
## Analytics Platform

> 92 mathematical factors · Zero AI ·
> Zero ML · Built solo · India

---

## 📱 Screenshots



---

## 🏗️ Architecture



### How It Works
User App (Android/Web)
↓
Firebase Auth + Firestore
↓
Cloudflare Workers (algo engine)
↙              ↘
AWS EC2 Mumbai    Firebase
(market data)     (user data)
↓
Angel One SmartAPI
(NSE licensed data)

---

## ⚙️ CI/CD Pipeline

Automated signed Android builds
via GitHub Actions:

- Push to main → build triggers
- npm install + Vite build
- Capacitor sync
- @capacitor/assets icon generation
- Keystore decode from GitHub Secrets
- Signed APK + AAB via Gradle
- Auto-release on GitHub Releases

---

## 🛠️ Tech Stack

**Frontend:** React 18, TypeScript,
Vite, Tailwind CSS, Capacitor

**Backend:** Node.js, Express-style
HTTP server, AWS EC2 Mumbai (ap-south-1)

**Algo Engine:** Cloudflare Workers
(5 workers, ephemeral computation)

**Database:** Firebase Firestore
(user data), MongoDB (market cache)

**Auth:** Firebase Authentication
(Google OAuth + Email OTP)

**Payments:** Razorpay (live,
webhook-verified, server-side)

**Market Data:** Angel One SmartAPI
(NSE licensed vendor)

**Notifications:** Firebase Cloud
Messaging + Capacitor Push Plugin

**CI/CD:** GitHub Actions
(automated signed APK + AAB builds)

---

## 📊 Key Features

- Live Nifty 50 price feed
- Full option chain (200+ strikes)
- PCR, MaxPain, GEX analytics
- IV + Greeks (Black-Scholes engine)
- FII/DII institutional flow data
- 92-factor Oracle Signal
- 9 dynamic market regime detection
- India VIX analytics
- Global market correlation data

---

## 🏢 Business

MSME Registered · UDYAM-MH-04-0301682
Maharashtra, India
niftyoracle.in@gmail.com

> Not SEBI registered. Not investment
> advice. Mathematical analytics only.