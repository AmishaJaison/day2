# Product Requirements Document (PRD)

## Product Name

Trip Cost Splitter

## Overview

Trip Cost Splitter is a lightweight web application that helps groups (friends, students, colleagues, families) fairly split fuel costs for trips. Users input trip and vehicle details such as distance, mileage, fuel price, and number of people. The app instantly calculates total fuel cost and an equal per-person split, and generates a clean, copyable text summary that can be shared via WhatsApp, SMS, or any messaging app.

## Goals & Objectives

* Make fuel cost splitting fast, fair, and transparent
* Eliminate confusion and disputes about trip expenses
* Provide a shareable summary that works well in messaging apps
* Keep the experience simple, mobile-first, and no-login required

## Target Users

* College students traveling together
* Friends on road trips
* Office colleagues carpooling
* Families sharing travel expenses

## User Problems

* Difficulty calculating fuel costs accurately
* Awkwardness or disputes while splitting money
* No simple tool that generates a clean, shareable summary
* Manual math errors

## Key Features

### 1. Trip Input Form

Users can manually enter all values:

* Distance (km)
* Vehicle mileage (km/l)
* Fuel price (₹/liter)
* Number of people in vehicle

Optional:

* Fuel type presets (Petrol / Diesel / Custom)
* Rounding preference (₹1, ₹5, exact)

### 2. Cost Calculation Engine

* Fuel required = Distance ÷ Mileage
* Total cost = Fuel required × Fuel price
* Per person cost = Total cost ÷ Number of people

### 3. Split Rules

* Equal split by default
* Optional toggle: include or exclude vehicle owner

### 4. Shareable Output (Core Feature)

Generated text block that is:

* Monospaced
* Copyable with one click
* Optimized for WhatsApp & SMS

Example output:

```
TRIP COST SPLIT
----------------
Total cost : ₹300
Distance   : 120 km
Mileage    : 40 km/l
Fuel price : ₹107.4 / l
People     : 3
----------------
Per person : ₹100
```

### 5. Actions

* Copy to clipboard
* Reset inputs

## User Flow

1. User opens website
2. Enters trip details
3. Clicks "Calculate Split"
4. Views total and per-person cost
5. Copies summary and shares it

## UI & Design Guidelines

* Minimal, clean layout
* Cream background with ink-black text
* Monospace font for numbers and output
* Card-based layout for form and results
* Large primary CTA button
* Tailwind-style utility classes

## Technical Requirements

* Frontend-only (HTML, CSS, JS)
* No authentication required
* Fully responsive (mobile-first)
* Clipboard API support
* No backend required (v1)

## Non-Goals (v1)

* Payment collection
* Expense history
* User accounts
* Advanced analytics

## Success Metrics

* Time to calculate split < 10 seconds
* High copy/share usage
* Low bounce rate on mobile

## Future Enhancements

* Multiple vehicles support
* Unequal splits
* Toll & parking cost add-ons
* Save/share via link
* PWA offline support
