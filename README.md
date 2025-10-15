# Equities Dashboard

A public, GitHub Pages–hosted equities dashboard with TradingView visuals and **near-live** data updated by **GitHub Actions** (JSON files).  
UI is React + TypeScript (Vite). No API keys are exposed in the browser.

---

## Live Site
- GitHub Pages URL: `https://<your-username>.github.io/equities-dashboard/`  
  (Appears after the first build to `/docs`.)

---

## Architecture

- **Frontend**: React + TS (Vite), hosted on **GitHub Pages** (`/docs`).
- **Data**: JSON files under `/data/` committed by a **scheduled GitHub Action** (1–5 min cadence).
- **Visuals**: TradingView widgets + your React components (layout unchanged).
- **Secrets**: Provider API keys stored as **Actions Secrets** (never in client code).

