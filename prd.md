# PRD: ROI Calculator for Acme Analytics

## Overview

An interactive ROI calculator embedded on the Acme Analytics landing page that lets growth marketing managers quantify the time and money they'd save by switching from manual reporting and gut-feel budgeting to Acme Analytics.

## Target User

Growth Marketing Manager at a Seed-to-Series-B SaaS startup (see persona.md). Solo or small team (1–3 people), running 3–5 channels, spending 5+ hours/week on manual reporting, making budget decisions on intuition.

## Goal

Give the persona a concrete, personalized dollar amount that answers: "Is this worth $49/mo for my team?" The answer should be obviously yes.

## User Inputs

The calculator collects 3 simple inputs via sliders with sensible defaults tuned to the persona:

| Input | Default | Range | Step |
|---|---|---|---|
| Hours spent on reporting per week | 5 hrs | 1–20 hrs | 1 |
| Monthly ad spend across all channels | $5,000 | $1,000–$50,000 | $1,000 |
| Number of marketing channels | 4 | 1–8 | 1 |

## Calculations

### 1. Time Savings

- **Assumption:** Acme Analytics automates 80% of manual reporting work.
- `hours_saved_per_week = hours_reporting * 0.8`
- `hours_saved_per_month = hours_saved_per_week * 4`
- `hours_saved_per_year = hours_saved_per_week * 52`
- **Dollar value:** Use an implied hourly rate of $75/hr (mid-level marketing manager at a startup).
- `time_savings_per_month = hours_saved_per_month * 75`
- `time_savings_per_year = hours_saved_per_year * 75`

### 2. Ad Spend Savings

- **Assumption:** AI-driven budget reallocation improves overall ROAS by 15%, scaled slightly by channel count (more channels = more optimization surface).
- `channel_multiplier = 1 + (num_channels - 1) * 0.03` — ranges from 1.0 (1 channel) to 1.21 (8 channels)
- `effective_improvement = 0.15 * channel_multiplier` — capped at 20%
- `ad_spend_saved_per_month = monthly_ad_spend * effective_improvement`
- `ad_spend_saved_per_year = ad_spend_saved_per_month * 12`

### 3. Total ROI

- `total_savings_per_month = time_savings_per_month + ad_spend_saved_per_month`
- `total_savings_per_year = total_savings_per_month * 12`
- `acme_cost_per_year = 49 * 12` ($588)
- `net_roi_per_year = total_savings_per_year - acme_cost_per_year`
- `roi_multiple = total_savings_per_year / acme_cost_per_year` (displayed as "Xr return")

## Output Display

Show 4 result cards that update in real time as sliders move:

| Metric | Format | Example |
|---|---|---|
| Hours saved per year | "X hrs/year" | "208 hrs/year" |
| Time value saved per year | "$X/year" | "$15,600/year" |
| Ad spend saved per year | "$X/year" | "$10,800/year" |
| ROI multiple | "Xr return on $588/yr" | "45x return on $588/yr" |

## Design Requirements

- Inline with the existing site — same font, colors (#4f46e5 accent), border-radius, responsive grid.
- Place it as a new section between "Social Proof" and the final CTA.
- Section label: "Calculate Your ROI"
- Section heading: "See what Acme saves you — with your actual numbers"
- Sliders should use the site's indigo accent color for the filled track.
- Results update live as the user drags sliders (no submit button).
- On mobile, stack sliders and result cards vertically.

## Assumptions Footnote

Display a small footnote below results:
> "Based on 80% reporting automation, $75/hr marketer rate, and 15% avg. ad spend improvement from AI-driven reallocation. Your results may vary."

## Out of Scope

- No backend / API calls — all math runs client-side in vanilla JS.
- No email capture or gating.
- No comparison to specific competitor tools.
