# Hotel Revenue Dashboard

A Power BI report on six UK hotels, built around the questions a hotel revenue manager deals with every week: which hotel is pulling its weight, when rates can go up, and which booking channels are costing more than they bring in.

![Overview page](screenshots/overview.png)

## What it answers

The report has three pages, and each one is built around a couple of questions.

**Overview** – How much did we make, and where did it come from? Room revenue, room nights, ADR, ancillary revenue and guest NPS, each compared with the same dates last year. Below that is a monthly revenue trend, a scorecard for each hotel, and three short call-outs that update when you filter.

**Pricing & Demand** – When are we busiest, and what can we charge? An ADR heatmap by hotel and month, ADR by room type, how far ahead people book, and cancellation and no-show rates.

![Pricing & Demand page](screenshots/pricing.png)

**Channels & Guests** – Where do bookings come from, and are guests happy? Revenue and cancellations by booking channel, commission paid, NPS by hotel, and guest ratings broken down by category.

![Channels & Guests page](screenshots/channels.png)

A few things the data shows:

- The Kensington Grand brings in about 27% of all room revenue.
- July is the peak month in both years, and December is the second spike.
- Booking.com accounts for 44% of all commission paid, and OTA bookings get cancelled almost twice as often as direct ones (about 22% vs 12%).
- Royal Mile has the happiest guests (NPS +43), even though it's one of the smaller hotels.
- Value for money is the lowest-rated part of the stay, at 3.89 out of 5.

## The data

[Hospitality & Hotel Revenue Management BI](https://www.kaggle.com/datasets/tundesundayadebayo/hospitality-and-hotel-revenue-management-dataset) on Kaggle, released under CC0. It covers six properties with stays from January 2025 to October 2026, split across seven CSV files: properties, room types, guests, reservations, ancillary spend, guest reviews, and a data dictionary.

**Why there's no occupancy or RevPAR.** These are the two numbers everyone expects on a hotel dashboard, so I want to explain why they're missing. The six hotels have 955 rooms, which works out to roughly 639,000 room nights available over the period. The reservations file only adds up to about 9,200 nights sold. That would put occupancy at 1.4% and RevPAR at around £4, which tells me the file is a sample of bookings rather than every booking the hotels took. Showing those numbers would be misleading, so I used measures that still hold up with sampled data: ADR, room revenue, room nights, and revenue per stay.

## How it's built

- **Data model:** a star schema with `reservations`, `ancillary_spend` and `guest_reviews` as fact tables, and `properties`, `room_types`, `guests` and a `Date` table around them. Auto date/time is turned off, so there's one shared date table instead of seven hidden ones.
- **Cleaning:** done in Power Query. Blank nationalities become "Unknown", and lead time is grouped into four bands.
- **Measures:** 76 DAX measures, kept in their own `_Measures` table and sorted into folders (Revenue, Demand, Guests, vs Prior Year, KPI Labels, Insights). Each one has a description you can read by hovering over it in Power BI.
- **Year-on-year:** "vs PY" always compares Jan to Oct 2026 with the same dates in 2025. The data stops at the end of October, so comparing 2026 with all of 2025 would make every number look like it dropped.
- **Insight cards:** the text in the call-outs on the right is written by DAX measures, so it changes when you filter by hotel or year.
- **Format:** saved as a Power BI Project (`.pbip`). Everything is plain text, so the changes show up properly on GitHub.

## Design choices

This is a **tactical** dashboard. It's for someone managing hotels week to week, not a live operations screen and not a board-level summary. That decided most of the layout:

- **Top-bar layout.** Navigation, filters and the KPI row all sit across the top, so you can answer "are we on track?" before reading anything else. I tried a left sidebar in the first mockup, and it took up space without adding anything.
- **Most important first.** KPIs at the top, trends in the middle, breakdowns and details at the bottom. Your eye moves top-left to bottom-right in the same order the questions get more detailed.
- **Every number has context.** Each KPI shows its change vs last year with an arrow: green when it went up, red when it went down. I tried coloring by good vs bad at first, but then a drop in cancellations and a rise in revenue were both green, and at a glance they read as the same thing. Direction-based color is quicker to scan; the arrow and the label carry the rest.
- **Color means something.** Navy and light blue for the data, and green and red only for up and down changes. Nothing else gets a color, so the arrows stand out.
- **Fixed after review.** The first version had a five-slice donut and a two-axis chart. I changed the donut to just rooms vs ancillary, and moved ADR out of the revenue chart and into the tooltip, because two axes on one chart can make a pattern look stronger than it is.

The page size is 1280×720. There's also a phone layout for the Power BI mobile app, with the KPIs and call-outs stacked so they read top to bottom:

<img src="screenshots/mobile.png" alt="Phone layout" width="260">

## Opening it yourself

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows only).
2. Clone this repo, or download the `.pbix` from the Releases page.
3. Open `HotelRevenue.pbip`.
4. Go to **Transform data → Edit parameters** and set **DataFolder** to the `data` folder on your computer. Keep the backslash at the end.
5. Click **Refresh**.

## Files

```
data/                         the 7 CSVs from Kaggle
HotelRevenue.SemanticModel/   tables, relationships and DAX measures (TMDL)
HotelRevenue.Report/          report pages and visuals (PBIR)
HotelRevenue-theme.json       custom theme: colors, fonts, card style
screenshots/                  images used in this README
```

## Credits

Dataset by Tunde Sunday Adebayo on Kaggle (CC0 1.0). Built by Jamie Nicole Benwick.
