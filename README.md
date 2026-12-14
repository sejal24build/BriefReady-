# BriefReady

BriefReady is a mobile-first, browser-only web application for freelancers and small teams. It turns vague client messages (English, Hinglish, or Devanagari Hindi) into honest, editable project briefs enforced by one core rule: **"No quote, no claim."**

## Features

- **Quote-Lock Verification (`src/lib/engine/quote-lock.ts`)**: Every `Confirmed` or `Unclear` item must quote the client's words. Minor typos are tolerated, while numbers, dates, amounts, and negations (e.g. `"blog nahi chahiye"`, `"ब्लॉग नहीं चाहिए"`) must match strictly.
- **Vague-Word Detection (`src/lib/engine/vague-words.ts`)**: Flags subjective/vague words (`"modern"`, `"ASAP"`, `"jaldi"`, `"sasta"`, `"जल्दी"`, etc.) and pairs each with a concrete follow-up question.
- **Multilingual Rule-Based Parser (`src/lib/engine/analyzer.ts`)**: Handles English, Hinglish, and Devanagari Hindi with zero server storage or login.
- **Editable Brief & Checklist (`src/lib/engine/brief-builder.ts`)**: Automatically leaves unsettled fields as `"To be confirmed"`.
- **Readiness Score (`src/lib/engine/scoring.ts`)**: Deterministic score out of 100 across scope, timeline, budget, goal, audience, and assets.
- **Prioritised Client Questions (`src/lib/engine/questions.ts`)**: Copy-ready templates for WhatsApp and Email.
- **Client Reply & New Scope Guard (`src/lib/engine/reply-updater.ts`)**: Resolves missing/unclear items from client replies and flags extra asks as `"New scope"` with Accept / Decline controls.
- **Export & Privacy-Safe Share Link (`src/lib/engine/export.ts`, `src/lib/engine/privacy.ts`)**: Copy, download `.md`, print, or share via URL with optional phone/email redaction.

## Tech Stack

- Next.js (App Router), TypeScript, Tailwind CSS, Zod, Lucide Icons, Vitest

## Getting Started

```bash
npm install
npm test
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.
