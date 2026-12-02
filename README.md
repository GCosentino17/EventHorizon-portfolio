# Event Horizon

**A Windows desktop app for tracking what a trip costs, from first booking to final split.**

> **Showcase only.** This repository holds screenshots and a written description. The source code is not published. No license to use, copy, modify or redistribute anything here is granted. See [Rights](#rights).

![Trip History screen showing eight trip cards with cover pictures, dates, places, totals and status labels](images/trip-history.png)

## What it does

### Keep every trip in one place
Each trip has dates, a place, the people who travelled, a budget and a status such as planning, active or completed. Trip History shows them as cards so you can open any trip in one click. A trip also holds a place-by-place itinerary and lodging details.

### Record spending
Add a purchase by hand, enter an itemized receipt, or import a bank statement from a CSV file, a PDF or a picture. Receipts can be scanned and read on the same computer. The ledger can be searched and sorted by date, vendor, category, who paid, price and location.

![Ledger for one trip listing fifteen purchases with date, vendor, category, who paid, price and location](images/ledger.png)

### See where the money went
Charts show spending by category and spending over time. You can see the average per day, the highest day and the days with no spending. Other views break spending down by person or by vendor.

![Charts for one trip: a category breakdown ring and a line of cumulative spending over the days of the trip](images/charts.png)

### Set budgets and compare with actual spending
Give the trip a total budget and a budget for each category. A bar shows how much is spent and how much is left. A chart sets budget against actual spending for each category.

![Budget against actual spending for each category, next to a bar chart of spending per person](images/budget-and-split.png)

### Split costs and settle up
Choose which purchases are shared. The app shows what each person paid, their fair share and the difference. It then lists who owes whom, and you can mark each payment as paid.

![Settle Up view listing what each of three people paid, their fair share, and two payments owed](images/settle-up.png)

### See purchases on a map and a calendar
Every purchase with a place is shown on a map. You can switch between street and satellite views and between points, how often you went somewhere, and how much you spent there. Stays and itinerary items can be shown too. A calendar beside the map shows each day's spending and the stays and plans for that day.

![Trip page with a street map of Portugal showing purchase points and a November calendar with daily spending and stays](images/map-and-calendar.png)

### Replay a trip on the map
The Timeline view plays a trip back day by day. A line follows the route, and a label shows the date, the latest purchase and the total spent so far.

![Timeline view zoomed on Lisbon with a route line and a label reading Day 2, Blue Door Bakery, spent so far](images/timeline.png)

### Compare trips
Pick two or more trips and compare total spend, cost per day and cost per person per day. A category chart and a trend over time sit below the table.

![Comparison of four trips with a table of totals and a bar chart of spending by category](images/comparison.png)

### Smaller features
- Export the Timeline as a video file.
- Trip photos kept with the trip.
- Print a trip report, or export to Excel.
- Back up and restore your data.
- Nine currencies.
- Light, dark or system theme.
- A "What's New" page after each update.

## How it was built

- Planned in writing first: a product requirements document, a user-interface specification, a brand book and wireframes, each with its own version number.
- Work is tracked in a ranked backlog, and each working session is logged.
- Built to written coding and database standards, named in the project as a coding guidelines framework and a database standard.
- Tested with automated tests of different kinds, plus scripted accessibility checks. These checks are not a third-party audit.
- Releases follow semantic versioning with a changelog. Changes reach the main version through a pull request, and automated checks run on that request before it is merged.

<details>
<summary>Dark theme</summary>

![Trip History screen in the dark theme](images/trip-history-dark.png)

![Ledger in the dark theme](images/ledger-dark.png)

![Charts in the dark theme](images/charts-dark.png)

![Budget and spending per person in the dark theme](images/budget-and-split-dark.png)

![Settle Up in the dark theme](images/settle-up-dark.png)

![Map and calendar in the dark theme](images/map-and-calendar-dark.png)

![Timeline in the dark theme](images/timeline-dark.png)

![Trip comparison in the dark theme](images/comparison-dark.png)

</details>

## Status

- **Status:** In development, before version 1.0.
- **Version:** 0.5.4, 2 December 2026.
- **Platform:** Windows desktop.
- **My role:** Product owner and developer: I define the requirements, direct AI coding tools to build the program, and review and test the results.
- **Download:** No download is offered.
- All data in the screenshots is fictional. The map and Timeline screenshots were taken with online maps switched on and show the map provider's required credit. The others were taken with online map and weather features switched off. No screenshot shows a Windows window frame, and the map background keeps its light style in the dark theme.
- This project was built with the help of AI coding tools. I decide what is built, write the requirements and specifications, set the standards the work must follow, and review and test the results before a release.

## Rights

Copyright © 2026 [[Giovanni Cosentino]]. **All rights reserved.**

The program, its source code, its design and its documentation are proprietary. The text and images in this repository are for viewing only. No permission is granted to copy, modify, merge, publish, distribute, sublicense, sell, or create derivative works without prior written permission. See [LICENSE](LICENSE).

## Contact

[[GCosentino@zoho.com]]
