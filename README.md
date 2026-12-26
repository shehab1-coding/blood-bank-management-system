# Blood Bank Management System

**Live demo:** https://shehab1-coding.github.io/blood-bank-management-system/ (data features need the back-end API running)

A front-end web app for managing a blood bank: donors, blood inventory,
requests, alerts and settings, with a dashboard that shows the overall
status at a glance.

## Pages

- **Login** (`index.html`) — sign in to the system.
- **Dashboard** (`page/dashboard.html`) — overview and quick stats.
- **Donors** (`page/donors.html`) — donor records and search.
- **Inventory** (`page/inventory.html`) — blood units by type and expiry.
- **Requests** (`page/requests.html`) — incoming blood requests.
- **Alerts** (`page/alerts.html`) — low-stock and expiry alerts.
- **Settings** (`page/setting.html`) — system settings.

## Built with

HTML, CSS and vanilla JavaScript. No build step. The pages call a separate
back-end API for donors, inventory, requests, alerts and login, so data
features need that API running.

## Run it

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000
