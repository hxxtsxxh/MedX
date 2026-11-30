<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="MedX: a medication app that identifies drugs from their barcodes with OpenFDA and flags interactions between them with Gemini" src=".github/readme/hero-light.svg" width="100%">
</picture>

**[Devpost](https://devpost.com/software/medx-d7tle6)** · **[Hacklytics 2025](https://hacklytics2025.devpost.com/)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/chips-dark.svg">
  <img alt="2nd place in the Healthcare track at Hacklytics 2025; 4-person team; 292 commits in 6 days" src=".github/readme/chips-light.svg" width="100%">
</picture>

## Why it exists

People on several prescriptions rarely know whether those drugs interact, and typing long generic names into a checker is error-prone. MedX lets you add a medication by scanning the barcode on the box, keeps your schedule and reminders, and asks an LLM to review the whole list for interactions, with severity and a recommendation for each pair it flags.

Built at **Hacklytics 2025** (Georgia Tech) by a team of four, where it won **Second in Healthcare**.

<p align="center">
  <img alt="Three pairs of MedX screens from the team's Devpost gallery: barcode scanning, the drug-interaction results, and the assistant chat" src=".github/readme/app-screens.png" width="100%">
</p>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/architecture-dark.svg">
  <img alt="MedX architecture: barcode scan or name search identifies a drug through OpenFDA, medications are stored in Firestore, and Gemini powers interaction checks, the assistant and PDF reports" src=".github/readme/architecture-light.svg" width="100%">
</picture>

- **Barcode to drug identity.** [`scan.tsx`](app/(app)/(tabs)/scan.tsx) reads the package barcode with `expo-camera`, drops the leading digit, and builds both common product-NDC layouts (4-4 and 5-3). It queries OpenFDA's `ndc.json` with the first and falls back to the second, so brand and generic names come from FDA data, not from the model.
- **Name search when there is no barcode.** [`medications.ts`](app/(app)/api/medications.ts) searches OpenFDA drug labels by brand or generic name prefix, retries with a fuzzy pattern when nothing matches, then enriches each hit from the NDC directory.
- **Interaction verdicts come from Gemini.** [`drugInteractions.ts`](app/(app)/api/drugInteractions.ts) sends the medication list with a strict prompt that asks for a JSON array of interactions with `HIGH`/`MODERATE`/`LOW` severity, description, dosage impact and recommendation. The response is stripped of code fences, parsed, and every entry is checked for shape and allowed values before it reaches the UI; malformed output becomes an empty result instead of a crash. These are LLM-generated, not clinically validated.
- **Context-aware assistant.** [`chatbot.ts`](app/(app)/api/chatbot.ts) gives Gemini the user's medication schedule for today and the next three days, plus app-navigation help, and keeps the conversation history.
- **Reports and reminders.** The home and profile tabs ask Gemini to summarize the medication schedule, render it to PDF with `expo-print` and open the share sheet. Dose reminders are scheduled with `expo-notifications`, and medications, notes and emergency contacts live in Firestore per user.

## Run it locally

```bash
git clone https://github.com/hxxtsxxh/MedX.git
cd MedX
npm install
npm run dev        # expo start; open in Expo Go, or press i / a for a simulator
```

The app expects a Firebase project (Auth and Firestore; config in [`firebaseConfig.js`](firebaseConfig.js)) and a `GEMINI_API_KEY` in a `.env` file, which [`app/config/env.ts`](app/config/env.ts) loads through `react-native-dotenv`.

## Stack

| Layer | Tools |
| --- | --- |
| App | React Native 0.76, Expo 52, Expo Router, TypeScript, React Native Paper, Moti |
| Device | expo-camera (barcodes), expo-notifications, expo-print, expo-sharing |
| Data | Firebase Auth, Cloud Firestore |
| APIs | OpenFDA (`drug/ndc`, `drug/label`), Google Gemini |

## Team

| | |
| --- | --- |
| [Heet Shah](https://github.com/hxxtsxxh) | Gemini integration (interaction checker, assistant, PDF reports), home, scan and interactions screens, medication and chat state |
| [Selina Wu](https://github.com/selinaaawu) | OpenFDA client and NDC extraction for barcode scanning |
| [Angela Huang](https://github.com/angelah1020) | Profile, emergency contacts, privacy settings and notes |
| [Alyn Kosasi](https://github.com/alynkosasi) | Notifications, daily notes, parts of login and home |

## License

[MIT](LICENSE)
