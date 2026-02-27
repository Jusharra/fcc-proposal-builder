# FCC Video Proposal Builder

A React-based tool for building structured, personalized video proposal scripts. Select a client profile, walk through a guided script framework, and record with a built-in teleprompter.

## Features

- **Client Profile Selector** — Choose from multiple configurable client types, each with tailored scripts, pricing anchors, and delivery guidance

- **4-Section Video Framework** — Each proposal follows a structured flow:
  1. **Introduction** — Hook the viewer, establish credibility, frame the problem
  2. **Case Studies** — Prove it with a relevant story
  3. **Live Solution** — Walk through deliverables and engagement phases
  4. **Call to Action** — One clear next step

- **Teleprompter Mode** — Full-screen scrolling script view with adjustable scroll speed for hands-free recording

- **Recording Timer** — Built-in REC/STOP timer to track video duration against per-section target times

- **Delivery Notes** — Section-specific coaching tips for tone, energy, and presentation technique

- **Pre-Recording Checklist** — Camera, lighting, personalization, and platform setup reminders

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
