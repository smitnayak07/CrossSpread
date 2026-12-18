# CrossSpread — HTML, CSS & Vanilla JavaScript

A responsive Indian-market information dashboard and cross-exchange spread calculator. Built with plain HTML5, CSS3 and vanilla JavaScript. No build step, package manager, backend or database is required.

## Run in VS Code
1. Extract the project ZIP.
2. Open the `crossspread-site` folder in VS Code.
3. Open `index.html` with the Live Server extension, or double-click `index.html` to open it in a browser.

## Project files
- `index.html` — page structure and sections
- `style.css` — responsive dark/light theme and layout
- `script.js` — sample market values, chart rendering, watchlist, navigation and spread calculator
- `assets/crossspread-logo.webp` — supplied CrossSpread logo

## Important data and trading limitations
The market and portfolio values are illustrative sample values, not live NSE/BSE quotes. No exchange API is connected, no user account is authenticated, and no order is placed. The scanner calculates an indicative price gap from the values displayed in the browser; it does not establish that an arbitrage trade is executable or profitable. Real use requires an authorised market-data source, suitable data-use permissions, verified instrument mapping, executable bid/ask depth, accurate charges and taxes, security controls and legal/compliance review.

The chart is drawn locally on canvas using generated illustrative price points. The website does not provide investment advice.
