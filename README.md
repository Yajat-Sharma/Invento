<div align="center">

<img src="assets/logo.png" alt="Invento logo" width="72" />

# Invento

**Smart inventory and expiry management for Indian retailers.**

Invento helps supermarket and shop owners track stock, catch products before they expire, record sales and see which items actually make money, all from one dashboard.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

<img src="docs/screenshots/home.png" alt="Invento landing page" width="900" />

</div>

---

## The problem

Small retailers lose money in two quiet ways: stock that expires on the shelf, and stock that sits unsold while fast movers run out. Most track this in a notebook or a spreadsheet. Invento turns it into alerts, timelines and reports they can act on.

## Features

| Area | What it does |
|---|---|
| **Inventory** | Products, categories and suppliers, with bulk Excel import and export |
| **Expiry tracking** | Alerts for low stock and near-expiry items, plus a calendar timeline of what expires when |
| **Waste recovery** | Logs expired stock so owners can see what is being lost and why |
| **Sales & purchasing** | Point-of-sale entry, transaction history, customers and purchase orders |
| **Reports** | ABC analysis (which few products drive most of the value), profitability and sales charts |
| **AI insights** | Sends a stock and expiry summary to Google Gemini and returns restocking and discount suggestions |
| **Multi-shop** | One account can run several shops and switch between them |
| **Team access** | Role-based access for owners, managers and staff |
| **Notifications** | Email alerts through EmailJS |

## Tech stack

- **Frontend:** HTML5, CSS3, vanilla JavaScript (no framework, no build step)
- **Data:** browser `localStorage`, managed by a shared app engine (`shared.js`) that handles multi-shop state
- **Libraries:** Chart.js (charts), SheetJS (Excel import/export), EmailJS (email alerts)
- **AI:** Google Gemini 2.5 Flash, called with the user's own API key
- **Hosting:** Vercel

## Project structure

```
├── index.html, login.html, signup.html   Landing and authentication
├── shop-select.html                      Multi-shop switcher
├── dashboard.html                        Metrics overview
├── products / categories / suppliers     Inventory management
├── sales / customers / purchase-orders   Transactions
├── alerts / calendar / expired           Expiry tracking and waste
├── reports.html                          ABC analysis and profitability
├── suggestions.html + suggestions.js     AI insights (Gemini)
├── team.html, settings.html, admin.html  Roles, preferences, super-admin
├── shared.js / shared.css                Core app engine and design system
└── auth.js                               Authentication and system emails
```

## Run locally

No install or build is needed.

```bash
git clone https://github.com/Yajat-Sharma/Invento.git
cd Invento
npx serve .
```

Then open `http://localhost:3000`. You can also open `index.html` directly in a browser.

To use AI insights, add a Gemini API key on the **AI Insights** page. The key stays in your browser.

## Limitations

- Data lives in the browser's `localStorage`, so it is per device and is not backed up to a server.
- Authentication runs in the browser and is meant for demos, not production use.

## Roadmap

- Move storage to a hosted database for real multi-device use
- Server-side authentication
- Barcode scanning for faster stock entry

---

<div align="center">
Built by <a href="https://github.com/Yajat-Sharma">Yajat Sharma</a> for Horizon Business Solutions
</div>
