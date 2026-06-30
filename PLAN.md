# CEO Demo — Shipping Quote Platform

A clickable, single-file browser demo to show a CEO. No server, no login —
double-click index.html and present. Built from the Obsidian canvas blueprint.

## What it is
A fake-but-believable shipping logistics platform with four story beats,
shown as tabs/sections inside one page so you can walk a CEO through it live.

## The four parts (from the canvas)

1. CUSTOMER SIDE  — the hook
   - A clean quote form: origin, destination, weight, package size, speed.
   - Click "Get Quote" -> instantly shows 2-3 priced shipping options
     (e.g. Standard / Express / Overnight) with price + delivery estimate.
   - Goal: feel fast, simple, polished. This is what a customer sees.

2. ADMIN SIDE  — the "behind the scenes"
   - A dashboard table of incoming quotes/shipments with status
     (Quoted / Booked / In Transit / Delivered).
   - A few summary stats up top (quotes today, revenue, active shipments).
   - Goal: show the CEO there's a real operation behind the pretty form.

3. API ACCESS  — the scale story (high-level, not real code)
   - A simple visual: "Other companies plug in -> our platform -> quotes back."
   - Show a sample request/response as a clean graphic, plus 2-3 bullets on
     what partners CAN do (auto-quote, auto-book, track) — NOT how it's coded.
   - Goal: communicate "this scales beyond our own website."

4. BUSINESS OPPORTUNITY  — the close
   - A short pitch section: market size, why a big brand partners with us,
     the win-win. A couple of headline numbers and 3 bullet reasons.
   - Goal: end on "here's why this is worth money."

## Ground rule (from canvas)
- ALL data is made-up / placeholder. Visibly label it as example data in the UI
  (badges on admin stats, business numbers, etc.) so nothing reads as real metrics.

## Design / approach
- Single self-contained index.html (HTML + CSS + JS inline). No build, no deps.
- Top nav with 4 buttons that switch between the four sections.
- Quote calculator uses simple JS math (distance-ish * weight * speed multiplier)
  so it produces real-feeling numbers without any backend.
- Sample data hard-coded for the admin table.
- Clean, modern, presentation-ready styling.

## Build order (one feature at a time)
- [ ] Step 1: Page shell + nav that switches between 4 empty sections.
- [ ] Step 2: Customer quote form + working price calculator.
- [ ] Step 3: Admin dashboard (stats + shipments table).
- [ ] Step 4: API access explainer section.
- [ ] Step 5: Business opportunity pitch section.
- [ ] Step 6: Polish styling, make it look CEO-ready.

## Out of scope (on purpose)
- No real backend, database, payments, or accounts.
- API section is a story/visual, not a working API.
