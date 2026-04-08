# 🌸 Flora — Free Period & Cycle Tracker App

A full-featured, AI-powered women's health app built with **React Native + Expo**, **Supabase**, and **Claude AI**. No subscription. No ads. Free forever.

---

## Features

| Feature | Description |
|---|---|
| 📅 Cycle tracking | Period, ovulation & fertile window prediction |
| 🌸 AI health chat | Claude-powered Flora AI answers health questions |
| 📊 Insights | Symptom patterns, mood trends, cycle history |
| 🗓️ Calendar | Color-coded cycle visualization |
| 🔔 Notifications | Period & ovulation reminders |
| 📴 Offline-first | Works without internet (AsyncStorage) |
| 🔐 Private | Supabase RLS — only you see your data |

---

## Tech Stack

| Layer | Tech |
|---|---|
| Mobile framework | React Native + Expo (SDK 51) |
| Routing | Expo Router (file-based) |
| State management | Zustand + AsyncStorage |
| Backend/Auth | Supabase (PostgreSQL + Auth) |
| AI assistant | Anthropic Claude API |
| Notifications | Expo Notifications |
| UI | Custom components + Linear Gradient |

---

## Project Structure

```
flora-app/
├── app/                        # Expo Router pages
│   ├── _layout.tsx             # Root layout (splash, store init)
│   ├── index.tsx               # Redirect → onboarding or tabs
│   ├── onboarding.tsx          # Onboarding flow (5 steps)
│   └── (tabs)/
│       ├── _layout.tsx         # Bottom tab navigator
│       ├── index.tsx           # Home (cycle ring + log)
│       ├── calendar.tsx        # Calendar screen
│       ├── ai.tsx              # Flora AI chat
│       ├── insights.tsx        # Analytics & insights
│       └── profile.tsx         # Settings & profile
│
├── src/
│   ├── screens/                # Screen components
│   │   ├── HomeScreen.tsx
│   │   ├── CalendarScreen.tsx
│   │   ├── AIScreen.tsx
│   │   ├── InsightsScreen.tsx
│   │   ├── OnboardingScreen.tsx
│   │   └── ProfileScreen.tsx
│   │
│   ├── lib/
│   │   ├── supabase.ts         # Supabase client
│   │   ├── claude.ts           # Claude API client
│   │   ├── cycleEngine.ts      # Cycle prediction algorithm
│   │   ├── notifications.ts    # Push notification helpers
│   │   └── theme.ts            # Colors, spacing, typography
│   │
│   ├── hooks/
│   │   ├── useCycle.ts         # Cycle predictions hook
│   │   └── useSupabaseSync.ts  # DB sync hook
│   │
│   ├── store/
│   │   └── appStore.ts         # Zustand global state
│   │
│   └── types/
│       └── database.ts         # Supabase type definitions
│
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql   # Full DB schema with RLS
│
├── .env.example
├── app.json
├── package.json
└── tsconfig.json
```

---

## Setup Guide

### 1. Clone & Install

```bash
git clone https://github.com/yourname/flora-app.git
cd flora-app
npm install
```

### 2. Set up Supabase

1. Go to [supabase.com](https://supabase.com) → New project
2. In SQL Editor, paste and run `supabase/migrations/001_initial_schema.sql`
3. Get your **Project URL** and **anon key** from Settings → API

### 3. Get Anthropic API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create API key
3. Add credits (≈$5 lasts months for personal use)

### 4. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:
```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJ...your-anon-key
EXPO_PUBLIC_ANTHROPIC_API_KEY=sk-ant-...your-key
```

### 5. Run the app

```bash
# Start Expo dev server
npm start

# iOS simulator
npm run ios

# Android emulator
npm run android

# Physical device → scan QR in Expo Go app
```

---

## Cycle Prediction Algorithm

Flora uses a standard **calendar method** with luteal phase calculation:

```
Ovulation day    = cycle_length - 14
Fertile window   = ovulation_day - 5  to  ovulation_day + 1
Next period      = last_period_date + cycle_length
```

The `cycleEngine.ts` module handles all predictions, phase detection, and calendar marking.

---

## Claude AI Integration

The `src/lib/claude.ts` module sends messages to the Anthropic API with:
- A system prompt that includes the user's current cycle context
- Full chat history (last 50 messages) for continuity
- A warm "Flora" persona focused on women's health

**Cost estimate:** ~$0.002 per conversation message. For a single user, this is virtually free.

---

## Supabase Database Schema

Three tables with full Row Level Security (RLS):

| Table | Purpose |
|---|---|
| `profiles` | User cycle settings & preferences |
| `daily_logs` | Per-day symptom, mood, flow logs |
| `cycle_records` | Historical cycle records |

All tables use RLS policies — users can only access their own data.

---

## Building for Production

### iOS (App Store)

```bash
npx eas build --platform ios --profile production
npx eas submit --platform ios
```

### Android (Play Store)

```bash
npx eas build --platform android --profile production
npx eas submit --platform android
```

Install EAS CLI first: `npm install -g eas-cli` and configure `eas.json`.

---

## Roadmap / Future Features

- [ ] Basal body temperature (BBT) charting
- [ ] Partner mode (share cycle data)
- [ ] Export data to PDF
- [ ] Apple Health / Google Fit integration
- [ ] Pregnancy week tracker
- [ ] Hindi language support
- [ ] Razorpay donation (optional support)
- [ ] Wearable/smartwatch companion

---

## License

MIT — free to use, fork, and modify.

Built with ❤️ using Claude AI + Supabase + Expo.
