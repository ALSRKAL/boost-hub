# BoostHub

**Social media services (SMM) panel - a bilingual Arabic/English dashboard for ordering, wallets and fulfillment, built on Next.js and Firebase.**

[النسخة العربية بالأسفل](#العربية)

## What it is

BoostHub is a complete SMM panel. Customers browse a synced service catalog, top up a wallet, place orders, and track them to completion. An admin console handles deposits, users and fulfillment. The interface is bilingual (Arabic/English) with a native RTL layout, and the app installs as a PWA.

## Features

- **Service catalog synced from an upstream SMM provider** - rates, min/max, refill/cancel/dripfeed flags and average completion times, mapped into a public catalog with a profit margin applied (`src/lib/provider-sync.ts`, `src/lib/order-engine.ts`).
- **Wallet and deposits** - balances are tracked in minor units (paise) to avoid floating-point errors (`src/lib/money.ts`). Users top up by UPI transfer and submit the reference; admins approve deposits from the console, with an FCM push to the `admins` topic on every new request.
- **Full order lifecycle** - idempotent placement via client request IDs, per-platform link validation, cancel and refill where the provider supports it, and status sync both live from the orders page (`useOrderAutoSync`) and scheduled (`/api/cron/sync-orders`, driven by GitHub Actions).
- **AI ordering assistant** - a chat assistant that understands how customers actually write: Gulf and Egyptian Arabic, Arabic number words, budgets and bare handles, parsed deterministically before any model call (`src/lib/agent-intent.ts`). A fallback router moves between AI providers, and all outbound model traffic is guarded against SSRF (`src/lib/ai-config.ts`).
- **Admin console** - deposits, all orders, users (`/admin`).
- **Bilingual ar/en with real RTL** - `?lang=` middleware for crawlers and shared links, a language cookie, per-language SEO metadata, and IBM Plex Sans/Mono.
- **PWA** - installable, with push notifications.

## Stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Firebase Auth + Firestore (client and Admin SDK) · Firebase Cloud Messaging · Vercel

## Getting started

```bash
npm install
npm run dev
```

Required environment variables:

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_FIREBASE_API_KEY`, `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`, `NEXT_PUBLIC_FIREBASE_PROJECT_ID`, `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`, `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`, `NEXT_PUBLIC_FIREBASE_APP_ID` | Firebase web app config |
| `FIREBASE_ADMIN_PROJECT_ID`, `FIREBASE_ADMIN_CLIENT_EMAIL`, `FIREBASE_ADMIN_PRIVATE_KEY` | Server-side Admin SDK access (`src/lib/firebase-admin.ts`) |
| `NEXT_PUBLIC_UPI_ID` | UPI account shown on the Add Funds page |
| `AI_API_KEY` (+ `AI_BASE_URL`, `AI_MODEL`, `AI_FALLBACK_MODELS`, optional `AI_ALT_*`) | The ordering assistant (`src/lib/ai-config.ts`) |

Firestore security rules and indexes ship in `firestore.rules` and `firestore.indexes.json`.

## Project layout

```
src/
  app/            routes: dashboard, new-order, services, orders, add-funds, admin, api/
  components/     UI primitives, layout, order flow, agent drawer
  context/        auth, language, agent state
  lib/            provider sync, order engine, money, i18n, agent intent and tools
  middleware.ts   ?lang= handling for crawlers and shared links
```

---

## License

Copyright © 2026 Mohammed Alsrkal. All rights reserved. The source is public to
be read and reviewed, not reused; see [LICENSE](LICENSE).

## العربية

**BoostHub** - لوحة خدمات سوشيال ميديا (SMM) كاملة: العميل يتصفح كتالوج خدمات محدّث من المزوّد، يشحن محفظته، يقدّم طلبه ويتابعه حتى الاكتمال، والإدارة عندها لوحة تحكم للإيداعات والمستخدمين والطلبات. الواجهة ثنائية اللغة (عربي/إنجليزي) مع دعم RTL أصلي، والتطبيق يتثبّت كـ PWA.

### المميزات

- **كتالوج خدمات متزامن مع مزوّد SMM** - الأسعار والحد الأدنى/الأقصى وخيارات التعويض والإلغاء والتنقيط، مع هامش ربح يُطبّق تلقائياً.
- **محفظة وإيداعات** - الأرصدة تُحفظ بالوحدة الصغرى (بيزة) لتفادي أخطاء الفاصلة العائمة. الشحن عبر تحويل UPI مع رقم المرجع، والإدارة تعتمد الإيداع من لوحة التحكم مع إشعار فوري للمشرفين.
- **دورة طلب كاملة** - تقديم محمي من التكرار، تحقق من الرابط حسب المنصة، إلغاء وتعويض حسب دعم المزوّد، ومزامنة حالة مباشرة ومجدولة عبر cron وGitHub Actions.
- **مساعد طلبات بالذكاء الاصطناعي** - يفهم طريقة كتابة العملاء فعلياً: عربي خليجي ومصري، أرقام بالكلمات، ميزانيات ويوزرات بدون رابط، ويحلّلها برمجياً قبل أي نموذج، مع موجّه احتياطي بين مزوّدي الذكاء الاصطناعي وحماية من SSRF.
- **لوحة إدارة** - الإيداعات، كل الطلبات، المستخدمون.
- **عربي/إنجليزي مع RTL حقيقي** - تبديل اللغة عبر `?lang=`، كوكي للغة، وبيانات SEO لكل لغة.

### التقنيات

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Firebase (Auth + Firestore + Cloud Messaging) · Vercel

### التشغيل محلياً

```bash
npm install
npm run dev
```

المتغيرات المطلوبة في جدول الإنجليزية بالأعلى، وقواعد أمان Firestore وفهارسه موجودة في `firestore.rules` و`firestore.indexes.json`.

### الترخيص

جميع الحقوق محفوظة © 2026 Mohammed Alsrkal. الكود منشور للاطلاع والمراجعة، ولا يُمنح أي ترخيص لاستخدامه أو نسخه أو تعديله أو توزيعه دون إذن مكتوب. التفاصيل في [LICENSE](LICENSE).
