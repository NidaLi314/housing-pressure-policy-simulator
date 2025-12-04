# Ontario Housing Pressure Dashboard & Mayor’s Policy Simulator

Interactive, data-driven dashboard and policy sandbox to explore housing pressure,
built with census and CMHC data for Ontario.

## Links

- 🌐 Live interactive dashboard (Please use Google Chrome): https://ralphwang-007.github.io/panel-3-dashboard/
- 🎥 Presentation video: https://www.youtube.com/watch?v=T7NUj_f1MdM&t=211s

## What this project does

- Panel 1: Province-wide map of core housing need (2016 & 2021), with filters and linked bar/ratio charts to show *where* pressure is highest and *what drives it* (adequacy, affordability, suitability).
- Panel 2: Analytical views connecting immigration, income, and rental demand, showing how Toronto compares to other cities under rental pressure.
- Panel 3: Mayor’s Housing Dashboard – a policy simulator where users apply tools (Greenbelt, vacancy tax, mid-rise zoning, etc.) and immediately see trade-offs between affordability, environment, and voter approval.

## Tech stack

- Built with: R Shiny / Python / Tableau.
- Data sources: 2016 & 2021 Census data, CMHC housing data for Ontario.

## Limitations

- Only covers 2016 & 2021, does not capture short-term shocks (e.g., Covid peak years).
- Does not distinguish renters vs. owners in all panels; future versions could extend this.
