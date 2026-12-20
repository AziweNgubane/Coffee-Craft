# Coffee Craft Management System

A management system prototype for **Coffee Craft**, a planned coffee shop selling coffees and cupcakes. It covers taking orders, managing the menu and stock, tracking sales and spotting low stock.

**Author:** Aziwe

> Coffee Craft is a business concept that has not opened yet. The menu items and prices in this project are sample data.

## Features
- **Point of sale:** build an order, adjust quantities, choose Cash, Card or EFT, and complete the sale. Stock is reduced automatically and sold-out items cannot be added.
- **Menu and stock:** add, edit and delete items with category, price, stock level and a low-stock alert level. Drinks can be left untracked.
- **Orders:** full sales history, void a sale (stock is returned) and download all orders as a CSV file
- **Dashboard:** sales today, number of orders, average order value, top sellers, stock alerts and a 7-day sales chart
- Responsive layout with a hamburger menu on screens under 800px

## Tech used
- HTML, CSS and vanilla JavaScript in a single file (`index.html`)
- Browser `localStorage` for menu items and orders
- Hash-based routing (`#dashboard`, `#pos`, `#menupage`, `#orders`) so it works as a single page

## How to run
1. Download `index.html`
2. Double-click it, or open the folder in VS Code and use the **Live Server** extension

## How it was built
I planned the system around the daily tasks of a small coffee shop (taking orders, tracking stock, checking sales), then built it in stages: the layout and navigation, the menu and stock manager, the point of sale, the orders history, and finally the dashboard. I used Claude (an AI assistant) to help write and debug the code, and I tested each feature in the browser.

## Limitations
This is a front-end prototype. Data is saved in the browser on one device only, and there are no staff logins yet.

## Planned next steps
- Staff accounts with owner and cashier roles
- Printable receipts and a daily closing report
- A real database so data is shared across devices
