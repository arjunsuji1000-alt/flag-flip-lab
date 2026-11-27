# Flag Flip Lab

A tiny A/B testing demo built for the Toggle Wars hackathon (Flagsmith Experimentation Hackathon).

## What it does
- Reads a feature flag (`checkout_button_variant`) from Flagsmith
- Changes the checkout button text based on the flag value:
  - A = "Buy Now"
  - B = "Get It Today!"
- Simulates 1000 visitors split randomly between A and B
- Shows conversion rate for each variant in a bar chart
- Declares the winning variant

## How Flagsmith is used
Flipping the flag value in the Flagsmith dashboard changes the live page without editing any code.

## How to run
1. Open `index.html` in a browser
2. Click "Simulate 1000 visitors"
3. Change the flag value in Flagsmith (A or B) and refresh the page to see the button change

## Tech
- HTML, JavaScript
- Flagsmith JS SDK
- Chart.js

## Built by
Arjunan