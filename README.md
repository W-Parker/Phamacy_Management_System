# Pharmacy Management System

**One system for the counter, the stock room and the owner's office.**
Sell faster, never lose track of stock or expiry dates, and see how the shop is really doing, from any screen in the shop.

> The pictures on this page show the system with **demo data**. The source code is private.
> The system is not downloaded from this page: see [How to get it](#how-to-get-it).

<img src="screenshots/01-dashboard-overview-banner.png" alt="The dashboard: today's sales, what needs attention, and sales through the day">

*Desktop screens of the working system. Click any picture for the full-size screen.*

---

## The problem

A pharmacy handles money, medicines and rules at the same time, and in most shops it is still kept on paper, in memory or in scattered spreadsheets. That is where the losses come from:

- **Medicines expire on the shelf.** Nobody notices until the batch is worth nothing.
- **Stock runs out at the wrong time.** The customer who is turned away goes to the next shop.
- **Counts never match.** The book says one thing, the shelf says another, and nobody can say where the difference went.
- **Cash goes missing.** The drawer is short at closing time, with no way to tell when or who.
- **Credit is forgotten.** Customers owe, the owner cannot say who or how much, and old debts quietly become losses.
- **Margins shrink unseen.** Supplier costs change, selling prices do not, and nobody notices.
- **The owner is blind when away.** The only way to know how the day went is to be there.
- **Rules are easy to let slip.** Controlled-drug records, fridge temperatures and licence renewals are forgotten until an inspector asks.
- **Nobody can be held to account.** A discount, a refund or a changed price, with no name on it.

## What the system does about it

| The problem | What the system does |
|---|---|
| Expired stock | Every batch has an expiry date. The oldest expiry is sold first, warnings start before the date (you choose how many days), selling a batch close to expiry needs a manager's approval, and expired stock is listed so it can be written off. |
| Stock-outs | Each product has a reorder level. Products that are low are listed, and a suggested order is prepared for you. |
| Counts that do not match | Every sale, delivery, return, write-off and recount moves the stock, and each movement is recorded with who did it and the new level. |
| Missing cash | Every seller works in a shift: the cash in the drawer at the start, a count at the end, and the difference shown. |
| Forgotten credit | Customer accounts with credit limits, who owes and for how long, reminders by WhatsApp or email, and payments received. |
| Shrinking margins | Cost and selling price are kept for every batch, price changes are recorded, and profit is shown by day, by category and by customer. |
| Owner not there | The dashboard shows today's sales and what needs attention, and every report can be exported to Excel. |
| Keeping the rules | A controlled-drugs register, a fridge temperature log, and a tracker that warns before a licence or certificate expires. |
| No accountability | Roles decide who sees and does what, risky actions need a manager's approval, and an activity log records who did what and when. |
| Lost data, no internet | It runs on the shop's own computer, so selling does not depend on the internet, and backups are made every six hours. |

## Why it matters

- **For the owner:** money stops leaking quietly through expiry, short drawers and forgotten credit, and the whole shop can be seen without being in it.
- **For the person at the counter:** a fast screen that finds a product by name, brand, generic name or barcode, sells it by the box, strip or tablet, and prints the receipt.
- **For the stock room:** every delivery, count and return recorded against its batch, so the shelf and the records agree.
- **For the customer:** the medicine they need is on the shelf, and the oldest stock is sold first.
- **For inspection day:** the registers, licences and records are already in order.
- **Built for pharmacies in Uganda:** prices in shillings, mobile money through MTN and Airtel, and a tracker for the NDA licence.

---

## What it does

### At the counter
- Retail and wholesale sales on one screen
- Find a product by name, brand, generic name or batch, or scan its barcode (reader or camera)
- Sell by the box, strip or single tablet; the system works out the stock
- Pay by cash, mobile money or credit, with part payments
- Discounts per line, proforma invoices, receipts, and a "last receipt" button

### Stock and expiry
- Every batch tracked with its expiry date; the oldest expiry is sold first
- Stock levels, reorder levels and a suggested order
- Orders to suppliers, receiving against the order, direct purchases and goods received notes
- Price changes recorded, supplier returns, recounts, and write-off of expired stock
- Fridge temperature log and a controlled-drugs register

### People and money
- Customer accounts with credit limits, statements and debts
- Suppliers and what is owed to them
- Shifts, cash-drawer counts and a day summary for each seller
- Expenses
- Staff roles and permissions, manager PIN approval for risky actions, and a full activity log

### Reports, in Excel and on paper
- Daily cash-up, sales (by day, week, month, category, cashier or customer), profit, best sellers and dead stock, and stock about to expire
- A chart for every report
- **Export to Excel** with the charts built in
- Every chart prints on its own page with the shop's letterhead

### Built for a working pharmacy
- Runs on the shop's own computer and starts by itself; daily selling does not need internet
- Backups every six hours, locked with a passphrase, with cloud and email copies as options
- Works on desktop, tablet and phone; light and dark themes
- Prices in shillings, mobile money requests (MTN and Airtel, through your own merchant account), and licence and certificate expiry alerts

---

## Contents

- [Dashboard](#dashboard)
- [Selling](#selling)
- [Products and stock](#products-and-stock)
- [People](#people)
- [Money and reports](#money-and-reports)
- [Admin and alerts](#admin-and-alerts)

---

## Dashboard

The first page after sign-in.

### Dashboard

Everything for today on one page: sales so far, what needs attention (expiring batches, low stock, debts, short drawers), sales through the day, how customers paid, and the last seven days.

<a href="screenshots/02-dashboard-attention-tiles-and-sales-today.png"><img src="screenshots/02-dashboard-attention-tiles-and-sales-today.png" alt="attention tiles and sales today" width="900"></a>

### The dashboard, screen by screen

The same page scrolled from top to bottom: sales, stock, money and what is about to expire, each with its own chart or list.

**Greeting, the three shortcuts, and what needs attention**

<a href="screenshots/03-dashboard-greeting-and-needs-your-attention.png"><img src="screenshots/03-dashboard-greeting-and-needs-your-attention.png" alt="greeting and needs your attention" width="900"></a>

**Today so far, sales through the day, and how customers paid**

<a href="screenshots/04-dashboard-today-so-far-and-sales-through-the-day.png"><img src="screenshots/04-dashboard-today-so-far-and-sales-through-the-day.png" alt="today so far and sales through the day" width="900"></a>

**The last seven days, stock health, your day, and performance**

<a href="screenshots/05-dashboard-last-seven-days-stock-health-and-performance.png"><img src="screenshots/05-dashboard-last-seven-days-stock-health-and-performance.png" alt="last seven days stock health and performance" width="900"></a>

**Sales on each day, money through the door, and credit**

<a href="screenshots/06-dashboard-sales-on-each-day-and-money-through-the-door.png"><img src="screenshots/06-dashboard-sales-on-each-day-and-money-through-the-door.png" alt="sales on each day and money through the door" width="900"></a>

**Share of sales by product category and by staff member, and what the sales cost**

<a href="screenshots/07-dashboard-share-of-sales-by-category-staff-and-profit.png"><img src="screenshots/07-dashboard-share-of-sales-by-category-staff-and-profit.png" alt="share of sales by category staff and profit" width="900"></a>

**Sales by weekday, and amount sold and profit by category**

<a href="screenshots/08-dashboard-sales-by-weekday-and-profit-by-category.png"><img src="screenshots/08-dashboard-sales-by-weekday-and-profit-by-category.png" alt="sales by weekday and profit by category" width="900"></a>

**Value of the stock on the shelf, stock levels, and money tied up in stock**

<a href="screenshots/09-dashboard-value-of-stock-and-money-tied-up.png"><img src="screenshots/09-dashboard-value-of-stock-and-money-tied-up.png" alt="value of stock and money tied up" width="900"></a>

**Money owed to us and by us, where the money was spent, and what is expiring soon**

<a href="screenshots/10-dashboard-money-owed-spending-and-expiring-soon.png"><img src="screenshots/10-dashboard-money-owed-spending-and-expiring-soon.png" alt="money owed spending and expiring soon" width="900"></a>

**The expiring-soon list**

<a href="screenshots/11-dashboard-expiring-soon-list.png"><img src="screenshots/11-dashboard-expiring-soon-list.png" alt="expiring soon list" width="900"></a>

**The running-low list**

<a href="screenshots/12-dashboard-running-low-list.png"><img src="screenshots/12-dashboard-running-low-list.png" alt="running low list" width="900"></a>

**Amount sold and profit by month, and best sellers**

<a href="screenshots/13-dashboard-monthly-profit-and-best-sellers.png"><img src="screenshots/13-dashboard-monthly-profit-and-best-sellers.png" alt="monthly profit and best sellers" width="900"></a>

## Selling

The counter, sales, debts, documents, shifts and day summary.

### Point of sale

A retail sale in progress. Search by name, brand, generic name or batch, or scan. Each line sells by box, strip or single unit with its own discount. Pay by cash, mobile money or credit.

<a href="screenshots/14-selling-point-of-sale-retail.png"><img src="screenshots/14-selling-point-of-sale-retail.png" alt="point of sale retail" width="900"></a>

### Point of sale, wholesale

The same counter in wholesale mode: wholesale prices, a named customer and a delivery option.

<a href="screenshots/15-selling-point-of-sale-wholesale.png"><img src="screenshots/15-selling-point-of-sale-wholesale.png" alt="point of sale wholesale" width="900"></a>

### Sales

Every sale in the chosen period, with totals, how it was paid, retail against wholesale by day, and what each seller sold.

<a href="screenshots/16-selling-sales-totals-and-how-it-was-paid.png"><img src="screenshots/16-selling-sales-totals-and-how-it-was-paid.png" alt="sales totals and how it was paid" width="900"></a><br>
<a href="screenshots/17-selling-sales-retail-vs-wholesale-and-by-staff.png"><img src="screenshots/17-selling-sales-retail-vs-wholesale-and-by-staff.png" alt="sales retail vs wholesale and by staff" width="900"></a><br>
<a href="screenshots/18-selling-sales-list-of-all-sales.png"><img src="screenshots/18-selling-sales-list-of-all-sales.png" alt="sales list of all sales" width="900"></a>

### Who owes

Customers with an unpaid balance, how long it has been owing, and buttons to remind them or receive a payment.

<a href="screenshots/19-selling-customers-who-owe.png"><img src="screenshots/19-selling-customers-who-owe.png" alt="customers who owe" width="900"></a>

### Credit notes

Returns recorded as credit notes: what came back, why, whether it went back on the shelf and how the customer was repaid.

<a href="screenshots/20-selling-credit-notes-returns.png"><img src="screenshots/20-selling-credit-notes-returns.png" alt="credit notes returns" width="900"></a>

### Debts cleared

Money received against old debts, kept apart from the day's sales: who paid, how, and what is still owing.

<a href="screenshots/21-selling-old-debts-cleared.png"><img src="screenshots/21-selling-old-debts-cleared.png" alt="old debts cleared" width="900"></a>

### Documents

Invoices, proforma invoices and goods received notes in one place.

<a href="screenshots/22-selling-documents.png"><img src="screenshots/22-selling-documents.png" alt="documents" width="900"></a>

### Invoices

Invoices with their status. An open invoice can be served at the counter and becomes a sale.

<a href="screenshots/23-selling-invoices.png"><img src="screenshots/23-selling-invoices.png" alt="invoices" width="900"></a>

### Proforma invoices

Quotations with a valid-until date and their status.

<a href="screenshots/24-selling-proforma-invoices.png"><img src="screenshots/24-selling-proforma-invoices.png" alt="proforma invoices" width="900"></a>

### Goods received notes

A note for each delivery received, with the invoice, who received it and a place for the signed copy.

<a href="screenshots/25-selling-goods-received-notes.png"><img src="screenshots/25-selling-goods-received-notes.png" alt="goods received notes" width="900"></a>

### Shifts

Each seller opens a shift with the cash in the drawer and closes it with a count. The system shows what was expected, what was counted and the difference.

<a href="screenshots/26-selling-shifts-and-cash-drawer.png"><img src="screenshots/26-selling-shifts-and-cash-drawer.png" alt="shifts and cash drawer" width="900"></a>

### Mobile money

Payment requests sent from the counter to the customer's phone, with the result of each.

<a href="screenshots/27-selling-mobile-money-requests.png"><img src="screenshots/27-selling-mobile-money-requests.png" alt="mobile money requests" width="900"></a>

### Messages sent

Receipts, invoices and payment reminders sent to customers by WhatsApp or email, with the result of each.

<a href="screenshots/28-selling-messages-sent.png"><img src="screenshots/28-selling-messages-sent.png" alt="messages sent" width="900"></a>

### Day summary

End-of-day figures for the whole shop and for each seller: total sold, how the money was paid, expenses, cash to hand over and the cash drawer.

<a href="screenshots/29-selling-day-summary-whole-shop.png"><img src="screenshots/29-selling-day-summary-whole-shop.png" alt="day summary whole shop" width="900"></a><br>
<a href="screenshots/30-selling-day-summary-sellers-side-by-side.png"><img src="screenshots/30-selling-day-summary-sellers-side-by-side.png" alt="day summary sellers side by side" width="900"></a><br>
<a href="screenshots/31-selling-day-summary-seller-takings-and-cash-drawer.png"><img src="screenshots/31-selling-day-summary-seller-takings-and-cash-drawer.png" alt="day summary seller takings and cash drawer" width="900"></a><br>
<a href="screenshots/32-selling-day-summary-last-seller-and-cash-drawer-short.png"><img src="screenshots/32-selling-day-summary-last-seller-and-cash-drawer-short.png" alt="day summary last seller and cash drawer short" width="900"></a>

## Products and stock

Products, prices, batches and expiry, orders, purchases, fridge log and the controlled-drugs register.

### All products

The product list with prices, packaging and stock, and who last changed each one. Filter by type or category, and search by name.

<a href="screenshots/33-stock-all-products.png"><img src="screenshots/33-stock-all-products.png" alt="all products" width="900"></a>

### Add a product

One form for a new product: names, units and prices, reorder level, shelf location and its first batch with the expiry date.

<a href="screenshots/34-stock-add-a-product-form.png"><img src="screenshots/34-stock-add-a-product-form.png" alt="add a product form" width="900"></a>

### Product prices

The retail and wholesale price of each unit of every product in stock, with its batches. Search by name or scan a barcode.

<a href="screenshots/35-stock-product-prices.png"><img src="screenshots/35-stock-product-prices.png" alt="product prices" width="900"></a>

### Stock levels

Stock at a glance: products in stock, out of stock and running low, shelf health, products per category, and batches expiring month by month.

<a href="screenshots/36-stock-levels-shelf-health-and-categories.png"><img src="screenshots/36-stock-levels-shelf-health-and-categories.png" alt="levels shelf health and categories" width="900"></a><br>
<a href="screenshots/37-stock-levels-batches-expiring-month-by-month.png"><img src="screenshots/37-stock-levels-batches-expiring-month-by-month.png" alt="levels batches expiring month by month" width="900"></a><br>
<a href="screenshots/38-stock-levels-every-product-list.png"><img src="screenshots/38-stock-levels-every-product-list.png" alt="levels every product list" width="900"></a>

### Stock levels by category

The same stock list grouped by category.

<a href="screenshots/39-stock-levels-by-category-shelf-health.png"><img src="screenshots/39-stock-levels-by-category-shelf-health.png" alt="levels by category shelf health" width="900"></a><br>
<a href="screenshots/40-stock-levels-by-category-batches-expiring.png"><img src="screenshots/40-stock-levels-by-category-batches-expiring.png" alt="levels by category batches expiring" width="900"></a><br>
<a href="screenshots/41-stock-levels-by-category-grouped-list.png"><img src="screenshots/41-stock-levels-by-category-grouped-list.png" alt="levels by category grouped list" width="900"></a>

### Batches and expiry

Every batch with its expiry date, quantity, cost, value and state, and a menu of actions for each.

<a href="screenshots/42-stock-batches-and-expiry.png"><img src="screenshots/42-stock-batches-and-expiry.png" alt="batches and expiry" width="900"></a>

### Expiring soon

The batches that expire within the warning period, soonest first.

<a href="screenshots/43-stock-expiring-soon.png"><img src="screenshots/43-stock-expiring-soon.png" alt="expiring soon" width="900"></a>

### Low stock

Products at or below their reorder level, with the quantity left and where they sit on the shelf.

<a href="screenshots/44-stock-low-stock.png"><img src="screenshots/44-stock-low-stock.png" alt="low stock" width="900"></a>

### Stock valuation

What the stock on hand is worth at cost and at retail, and the profit it would bring.

<a href="screenshots/45-stock-valuation.png"><img src="screenshots/45-stock-valuation.png" alt="valuation" width="900"></a>

### Stock movements

Every change to stock (sold, received, written off, counted) with the amount, the new level and who did it.

<a href="screenshots/46-stock-movements.png"><img src="screenshots/46-stock-movements.png" alt="movements" width="900"></a>

### Orders

Orders to suppliers, waiting or received. Receive against an order, print it or share it.

<a href="screenshots/47-stock-orders-to-suppliers.png"><img src="screenshots/47-stock-orders-to-suppliers.png" alt="orders to suppliers" width="900"></a>

### New order

Start an order by typing or scanning a product, choose the supplier and save.

<a href="screenshots/48-stock-new-order.png"><img src="screenshots/48-stock-new-order.png" alt="new order" width="900"></a>

### New direct purchase

Enter a purchase in lines (product, quantity, unit, cost, batch and expiry) plus transport and other costs. The system works out the total.

<a href="screenshots/49-stock-direct-purchases-list.png"><img src="screenshots/49-stock-direct-purchases-list.png" alt="direct purchases list" width="900"></a>

### Fridge log

Temperature readings for each fridge, flagged when out of range, with a warning when a reading is overdue.

<a href="screenshots/50-stock-fridge-temperature-log.png"><img src="screenshots/50-stock-fridge-temperature-log.png" alt="fridge temperature log" width="900"></a>

### Controlled drugs register

Every controlled drug received and dispensed, with who handled it and who approved it. Buyer details are hidden in this picture.

<a href="screenshots/51-stock-controlled-drugs-register.png"><img src="screenshots/51-stock-controlled-drugs-register.png" alt="controlled drugs register" width="900"></a>

## People

Customers, suppliers and staff.

### Customers

Customer accounts with what each owes and their credit limit, and buttons for a statement, edit and remove. Contact details are hidden in this picture.

<a href="screenshots/52-people-customers.png"><img src="screenshots/52-people-customers.png" alt="customers" width="900"></a>

### Suppliers

The supplier list with what the shop owes each one, and a button to record a payment. Contact details are hidden in this picture.

<a href="screenshots/53-people-suppliers.png"><img src="screenshots/53-people-suppliers.png" alt="suppliers" width="900"></a>

### What we owe suppliers

Supplier balances by age: current, 31 to 60, 61 to 90 and over 90 days.

<a href="screenshots/54-people-what-we-owe-suppliers.png"><img src="screenshots/54-people-what-we-owe-suppliers.png" alt="what we owe suppliers" width="900"></a>

### Staff

Staff accounts with their role and sign-in status, and controls to lock an account or reset a password or PIN.

<a href="screenshots/55-people-staff-accounts.png"><img src="screenshots/55-people-staff-accounts.png" alt="staff accounts" width="900"></a>

## Money and reports

Expenses and reports. Each report has a chart, a table, print and Excel export.

### Expenses

Money spent by the shop, by category and how it was paid, with totals.

<a href="screenshots/56-money-expenses.png"><img src="screenshots/56-money-expenses.png" alt="expenses" width="900"></a>

### Daily cash-up

The day's cash-up: money through the door, money taken at the counter, expenses, and money in and out.

<a href="screenshots/57-money-report-daily-cash-up.png"><img src="screenshots/57-money-report-daily-cash-up.png" alt="report daily cash up" width="900"></a>

### Sales by day

Sales, revenue and profit by day, as a chart and a table. Every report exports to Excel.

<a href="screenshots/58-money-report-sales-by-day-chart.png"><img src="screenshots/58-money-report-sales-by-day-chart.png" alt="report sales by day chart" width="900"></a>

### Sales and profit by day, table

Each day's sales, revenue, cost, profit and margin.

<a href="screenshots/59-money-report-sales-and-profit-by-day-table.png"><img src="screenshots/59-money-report-sales-and-profit-by-day-table.png" alt="report sales and profit by day table" width="900"></a>

### Sales by category

The share of sales by product category, and the biggest categories by amount and profit.

<a href="screenshots/60-money-report-sales-by-category-share.png"><img src="screenshots/60-money-report-sales-by-category-share.png" alt="report sales by category share" width="900"></a><br>
<a href="screenshots/61-money-report-sales-by-category-table.png"><img src="screenshots/61-money-report-sales-by-category-table.png" alt="report sales by category table" width="900"></a>

### Profit

Where the money from sales went (cost of goods and profit) and the profit made on each customer.

<a href="screenshots/62-money-report-profit-where-the-money-went.png"><img src="screenshots/62-money-report-profit-where-the-money-went.png" alt="report profit where the money went" width="900"></a><br>
<a href="screenshots/63-money-report-profit-by-customer.png"><img src="screenshots/63-money-report-profit-by-customer.png" alt="report profit by customer" width="900"></a>

### Best sellers and dead stock

The best sellers by amount, and the products that are not selling, with the days of cover left.

<a href="screenshots/64-money-report-best-sellers.png"><img src="screenshots/64-money-report-best-sellers.png" alt="report best sellers" width="900"></a><br>
<a href="screenshots/65-money-report-stock-days-of-cover.png"><img src="screenshots/65-money-report-stock-days-of-cover.png" alt="report stock days of cover" width="900"></a>

### Expiry by month

The money in stock that will expire, month by month, and the batches that have already expired.

<a href="screenshots/66-money-report-expiry-by-month-chart.png"><img src="screenshots/66-money-report-expiry-by-month-chart.png" alt="report expiry by month chart" width="900"></a><br>
<a href="screenshots/67-money-report-expiry-by-month-batches.png"><img src="screenshots/67-money-report-expiry-by-month-batches.png" alt="report expiry by month batches" width="900"></a>

## Admin and alerts

Approvals, settings, licences, the activity log and notifications.

### Manager overrides

Every time a manager's approval was needed for a risky action, with the rule, who asked and who approved.

<a href="screenshots/68-admin-manager-overrides.png"><img src="screenshots/68-admin-manager-overrides.png" alt="manager overrides" width="900"></a>

### Shop settings

The shop profile, document number letters, receipt paper and footer, and warnings and approvals. Shop name, logo and contact details are hidden in this picture.

<a href="screenshots/69-admin-settings-shop-profile.png"><img src="screenshots/69-admin-settings-shop-profile.png" alt="settings shop profile" width="900"></a><br>
<a href="screenshots/70-admin-settings-documents-and-warnings.png"><img src="screenshots/70-admin-settings-documents-and-warnings.png" alt="settings documents and warnings" width="900"></a><br>
<a href="screenshots/71-admin-settings-approvals-and-things-to-watch.png"><img src="screenshots/71-admin-settings-approvals-and-things-to-watch.png" alt="settings approvals and things to watch" width="900"></a>

### Customisation

The units the shop defines for itself (box, strip, tablet and so on), where each is used, and the product categories.

<a href="screenshots/72-admin-settings-units.png"><img src="screenshots/72-admin-settings-units.png" alt="settings units" width="900"></a><br>
<a href="screenshots/73-admin-settings-units-and-categories.png"><img src="screenshots/73-admin-settings-units-and-categories.png" alt="settings units and categories" width="900"></a><br>
<a href="screenshots/74-admin-settings-product-categories.png"><img src="screenshots/74-admin-settings-product-categories.png" alt="settings product categories" width="900"></a>

### Licences

Licence and certificate tracker with expiry countdowns, renewal and attached files. Reference numbers are hidden in this picture.

<a href="screenshots/75-admin-settings-licences.png"><img src="screenshots/75-admin-settings-licences.png" alt="settings licences" width="900"></a>

### Activity log

Who did what and when: sign-ins, sales, shift closing and more.

<a href="screenshots/76-admin-activity-log.png"><img src="screenshots/76-admin-activity-log.png" alt="activity log" width="900"></a><br>
<a href="screenshots/77-admin-activity-log-more-entries.png"><img src="screenshots/77-admin-activity-log-more-entries.png" alt="activity log more entries" width="900"></a>

### Notifications

Everything that needs attention in one list: batches about to expire, products low in stock, anything worth a question, and new versions.

<a href="screenshots/78-admin-notifications.png"><img src="screenshots/78-admin-notifications.png" alt="notifications" width="900"></a>

---

## How to get it

The system is not downloaded from this page, and its source code is not shared.
To have it set up in your pharmacy, ask the owner, **Wyclif Parker**.

Message [@W-Parker](https://github.com/W-Parker) on GitHub.

## Built with

React and TypeScript on the screen, a NestJS service behind it, and a PostgreSQL database. Backed by hundreds of automated tests.

## Licence

Copyright © 2026 Wyclif Parker. All rights reserved.
This repository holds documentation and screenshots only. The software's source code is private and is not licensed for copying, redistribution or reuse.
