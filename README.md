# FCC Video Proposal Builder

An internal sales tool built for **First Choice Cyber** that generates structured, personalized video proposal scripts for healthcare AI governance engagements.

## What It Does

The Video Proposal Builder provides ready-to-read scripts for recording personalized video proposals to prospective clients. It covers the full sales conversation — from the opening hook through case studies, live solution demos, and the closing call to action.

### Key Features

- **Client Profile Selector** — Choose from four client types, each with tailored scripts, pricing anchors, and delivery guidance:
  - Small Dental Practice (1–3 locations)
  - Dental Group / DSO (4–20 locations)
  - Healthcare SaaS (tech companies)
  - Health System / IDN (enterprise)

- **4-Section Video Framework** — Each proposal follows a proven structure:
  1. **Introduction** — Hook the viewer, establish credibility, frame the problem
  2. **Case Studies** — Prove it with a relevant, anonymous client story
  3. **Live Solution** — Walk through actual deliverables and engagement phases
  4. **Call to Action** — One clear next step (the discovery call)

- **Teleprompter Mode** — Full-screen scrolling script view with adjustable speed for live recording sessions

- **Recording Timer** — Built-in REC/STOP timer to track video duration against target times

- **Delivery Notes** — Section-specific coaching tips for tone, energy, and presentation technique

- **Pre-Recording Checklist** — Camera, lighting, personalization, and platform reminders

## Tech Stack

- React 19
- Vite 7
- No external UI libraries — all styling is inline for zero-dependency portability

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Usage

1. Select a **client profile** that matches your prospect
2. Walk through each **video section** in order
3. Personalize the `[bracketed placeholders]` with client-specific details
4. Toggle **Teleprompter Mode** when you're ready to record
5. Hit **REC** and deliver the script naturally

## License

Private — First Choice Cyber internal use only.
