# SpaceSync — AI Lab Presentation Script (Technical Main / Simple Team · Under 3 Min)

- **Main Speaker (You · 80% · Technical):** Slides **01–06, 09, 10** → **`2:06`**
- **Speaker 2 (10% · Non-Technical):** Slide **07** → **`16s`**
- **Speaker 3 (10% · Non-Technical):** Slide **08** → **`16s`**
- **Total Runtime:** **`2:38`**

| Slide | Speaker | Time | Spoken Line |
| :---: | :--- | :---: | :--- |
| **01** | **Main** | `15s` | "SpaceSync is a Next.js 14 lab inventory and checkout app. It tracks 102 seeded units across 5 SKUs — 83 available, 19 loaned — with Supabase and a local fallback store." |
| **02** | **Main** | `16s` | "Paper logs have no schema validation or live state. SpaceSync links student identity, operating-voltage metadata, and Server-Sent Events on `/api/events`." |
| **03** | **Main** | `16s` | "`/scan` supports camera reticle check-in plus Code 128 and QR fallback against 6 seeded Class IX A records in `lib/seed-data.ts`. Admin overrides require PIN `8888`." |
| **04** | **Main** | `16s` | "`POST /api/recognize-component` takes a base64 canvas frame, queries OpenRouter or Gemini Vision with local fallback, and returns voltage, pinout, and warning JSON." |
| **05** | **Main** | `17s` | "Seed stock from `lib/seed-data.ts`: ESP32 12/15 at 3.3V, Uno R3 18/20 at 5V, MPU6050 9/12 over I2C, SG90 24/30 PWM, HC-SR04 20/25 ultrasonic. 19 units checked out." |
| **06** | **Main** | `17s` | "Pipeline: capture base64 frame, classify in `/api/recognize-component`, return voltage and pinout schema, decrement `availableQty`, and broadcast over `/api/events`. Over to [Speaker 2]." |
| **07** | **Speaker 2** | `16s` | "Students get a printed ID card that is the same size as a regular bank card. It has both a barcode and a QR code, so checking in at the kiosk takes one scan. Next is [Speaker 3]." |
| **08** | **Speaker 3** | `16s` | "Borrowing a part takes four steps: scan your card, take a photo of the part, read the safety note, and press confirm. Returning works the same way and adds the part back to stock." |
| **09** | **Main** | `16s` | "`test-results.json` records 60/60 E2E tests passing in 5.12 ms in-memory. Plus 27 adversarial stress checks and 21 invariant proofs over 60,000 fuzz cycles for stock bounds." |
| **10** | **Main** | `13s` | "In total: 8 App Router pages, 2 API routes, TypeScript 5.5, Supabase with local fallback. Run `npm run dev` to start the kiosk or `npm run test:e2e` to verify. Thank you." |
