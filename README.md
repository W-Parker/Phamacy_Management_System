# Pharmacy Management System

**One system for the counter, the stock room and the owner's office.**
Sell faster, never lose track of stock or expiry dates, and see how the shop is really doing, from any screen in the shop.

> The pictures on this page show the system with **demo data**. The source code is private.
> The system is not downloaded from this page: see [How to get it](#how-to-get-it).

<img src="screenshots/hero.png" alt="The dashboard: today's sales, what needs attention, and sales through the day">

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

<a href="screenshots/01-dashboard-01.png"><img src="screenshots/01-dashboard-01.png" alt="Dashboard" width="900"></a>

### The dashboard, screen by screen

The same page scrolled from top to bottom: sales, stock, money and what is about to expire, each with its own chart or list.

**Greeting, the three shortcuts, and what needs attention**

<a href="screenshots/dashboard-01-greeting-and-needs-your-attention.png"><img src="screenshots/dashboard-01-greeting-and-needs-your-attention.png" alt="Greeting, the three shortcuts, and what needs attention" width="900"></a>

**Today so far, sales through the day, and how customers paid**

<a href="screenshots/dashboard-02-today-so-far-and-sales-through-the-day.png"><img src="screenshots/dashboard-02-today-so-far-and-sales-through-the-day.png" alt="Today so far, sales through the day, and how customers paid" width="900"></a>

**The last seven days, stock health, your day, and performance**

<a href="screenshots/dashboard-03-last-seven-days-stock-health-and-performance.png"><img src="screenshots/dashboard-03-last-seven-days-stock-health-and-performance.png" alt="The last seven days, stock health, your day, and performance" width="900"></a>

**Sales on each day, money through the door, and credit**

<a href="screenshots/dashboard-04-sales-on-each-day-and-money-through-the-door.png"><img src="screenshots/dashboard-04-sales-on-each-day-and-money-through-the-door.png" alt="Sales on each day, money through the door, and credit" width="900"></a>

**Share of sales by product category and by staff member, and what the sales cost**

<a href="screenshots/dashboard-05-share-of-sales-by-category-staff-and-profit.png"><img src="screenshots/dashboard-05-share-of-sales-by-category-staff-and-profit.png" alt="Share of sales by product category and by staff member, and what the sales cost" width="900"></a>

**Sales by weekday, and amount sold and profit by category**

<a href="screenshots/dashboard-06-sales-by-weekday-and-profit-by-category.png"><img src="screenshots/dashboard-06-sales-by-weekday-and-profit-by-category.png" alt="Sales by weekday, and amount sold and profit by category" width="900"></a>

**Value of the stock on the shelf, stock levels, and money tied up in stock**

<a href="screenshots/dashboard-07-value-of-stock-and-money-tied-up.png"><img src="screenshots/dashboard-07-value-of-stock-and-money-tied-up.png" alt="Value of the stock on the shelf, stock levels, and money tied up in stock" width="900"></a>

**Money owed to us and by us, where the money was spent, and what is expiring soon**

<a href="screenshots/dashboard-08-money-owed-spending-and-expiring-soon.png"><img src="screenshots/dashboard-08-money-owed-spending-and-expiring-soon.png" alt="Money owed to us and by us, where the money was spent, and what is expiring soon" width="900"></a>

**The expiring-soon list**

<a href="screenshots/dashboard-09-expiring-soon-list.png"><img src="screenshots/dashboard-09-expiring-soon-list.png" alt="The expiring-soon list" width="900"></a>

**The running-low list**

<a href="screenshots/dashboard-10-running-low-list.png"><img src="screenshots/dashboard-10-running-low-list.png" alt="The running-low list" width="900"></a>

**Amount sold and profit by month, and best sellers**

<a href="screenshots/dashboard-11-monthly-profit-and-best-sellers.png"><img src="screenshots/dashboard-11-monthly-profit-and-best-sellers.png" alt="Amount sold and profit by month, and best sellers" width="900"></a>

## Selling

The counter, sales, debts, documents, shifts and day summary.

### Point of sale

A retail sale in progress. Search by name, brand, generic name or batch, or scan. Each line sells by box, strip or single unit with its own discount. Pay by cash, mobile money or credit.

<a href="screenshots/02-point-of-sale-01.png"><img src="screenshots/02-point-of-sale-01.png" alt="Point of sale" width="900"></a>

### Point of sale, wholesale

The same counter in wholesale mode: wholesale prices, a named customer and a delivery option.

<a href="screenshots/03-point-of-sale-wholesale-01.png"><img src="screenshots/03-point-of-sale-wholesale-01.png" alt="Point of sale, wholesale" width="900"></a>

### Sales

Every sale in the chosen period, with totals, how it was paid, retail against wholesale by day, and what each seller sold.

<a href="screenshots/04-sales-01.png"><img src="screenshots/04-sales-01.png" alt="Sales" width="900"></a><br>
<a href="screenshots/04-sales-02.png"><img src="screenshots/04-sales-02.png" alt="Sales" width="900"></a><br>
<a href="screenshots/04-sales-03.png"><img src="screenshots/04-sales-03.png" alt="Sales" width="900"></a>

### Who owes

Customers with an unpaid balance, how long it has been owing, and buttons to remind them or receive a payment.

<a href="screenshots/05-sales-who-owes-01.png"><img src="screenshots/05-sales-who-owes-01.png" alt="Who owes" width="900"></a>

### Credit notes

Returns recorded as credit notes: what came back, why, whether it went back on the shelf and how the customer was repaid.

<a href="screenshots/06-sales-credit-notes-01.png"><img src="screenshots/06-sales-credit-notes-01.png" alt="Credit notes" width="900"></a>

### Debts cleared

Money received against old debts, kept apart from the day's sales: who paid, how, and what is still owing.

<a href="screenshots/07-sales-debts-cleared-01.png"><img src="screenshots/07-sales-debts-cleared-01.png" alt="Debts cleared" width="900"></a>

### Documents

Invoices, proforma invoices and goods received notes in one place.

<a href="screenshots/08-documents-01.png"><img src="screenshots/08-documents-01.png" alt="Documents" width="900"></a>

### Invoices

Invoices with their status. An open invoice can be served at the counter and becomes a sale.

<a href="screenshots/09-invoices-01.png"><img src="screenshots/09-invoices-01.png" alt="Invoices" width="900"></a>

### Proforma invoices

Quotations with a valid-until date and their status.

<a href="screenshots/10-proforma-invoices-01.png"><img src="screenshots/10-proforma-invoices-01.png" alt="Proforma invoices" width="900"></a>

### Goods received notes

A note for each delivery received, with the invoice, who received it and a place for the signed copy.

<a href="screenshots/11-goods-received-notes-01.png"><img src="screenshots/11-goods-received-notes-01.png" alt="Goods received notes" width="900"></a>

### Shifts

Each seller opens a shift with the cash in the drawer and closes it with a count. The system shows what was expected, what was counted and the difference.

<a href="screenshots/12-shifts-01.png"><img src="screenshots/12-shifts-01.png" alt="Shifts" width="900"></a>

### Mobile money

Payment requests sent from the counter to the customer's phone, with the result of each.

<a href="screenshots/13-mobile-money-01.png"><img src="screenshots/13-mobile-money-01.png" alt="Mobile money" width="900"></a>

### Messages sent

Receipts, invoices and payment reminders sent to customers by WhatsApp or email, with the result of each.

<a href="screenshots/14-messages-sent-01.png"><img src="screenshots/14-messages-sent-01.png" alt="Messages sent" width="900"></a>

### Day summary

End-of-day figures for the whole shop and for each seller: total sold, how the money was paid, expenses, cash to hand over and the cash drawer.

<a href="screenshots/15-day-summary-01.png"><img src="screenshots/15-day-summary-01.png" alt="Day summary" width="900"></a><br>
<a href="screenshots/15-day-summary-02.png"><img src="screenshots/15-day-summary-02.png" alt="Day summary" width="900"></a><br>
<a href="screenshots/15-day-summary-03.png"><img src="screenshots/15-day-summary-03.png" alt="Day summary" width="900"></a><br>
<a href="screenshots/15-day-summary-04.png"><img src="screenshots/15-day-summary-04.png" alt="Day summary" width="900"></a>

## Products and stock

Products, prices, batches and expiry, orders, purchases, fridge log and the controlled-drugs register.

### All products

The product list with prices, packaging and stock, and who last changed each one. Filter by type or category, and search by name.

<a href="screenshots/16-all-products-01.png"><img src="screenshots/16-all-products-01.png" alt="All products" width="900"></a>

### Add a product

One form for a new product: names, units and prices, reorder level, shelf location and its first batch with the expiry date.

<a href="screenshots/18-add-product-01.png"><img src="screenshots/18-add-product-01.png" alt="Add a product" width="900"></a>

### Product prices

The retail and wholesale price of each unit of every product in stock, with its batches. Search by name or scan a barcode.

<a href="screenshots/19-product-prices-01.png"><img src="screenshots/19-product-prices-01.png" alt="Product prices" width="900"></a>

### Stock levels

Stock at a glance: products in stock, out of stock and running low, shelf health, products per category, and batches expiring month by month.

<a href="screenshots/21-stock-levels-01.png"><img src="screenshots/21-stock-levels-01.png" alt="Stock levels" width="900"></a><br>
<a href="screenshots/21-stock-levels-02.png"><img src="screenshots/21-stock-levels-02.png" alt="Stock levels" width="900"></a><br>
<a href="screenshots/21-stock-levels-03.png"><img src="screenshots/21-stock-levels-03.png" alt="Stock levels" width="900"></a>

### Stock levels by category

The same stock list grouped by category.

<a href="screenshots/22-stock-levels-by-category-01.png"><img src="screenshots/22-stock-levels-by-category-01.png" alt="Stock levels by category" width="900"></a><br>
<a href="screenshots/22-stock-levels-by-category-02.png"><img src="screenshots/22-stock-levels-by-category-02.png" alt="Stock levels by category" width="900"></a><br>
<a href="screenshots/22-stock-levels-by-category-03.png"><img src="screenshots/22-stock-levels-by-category-03.png" alt="Stock levels by category" width="900"></a>

### Batches and expiry

Every batch with its expiry date, quantity, cost, value and state, and a menu of actions for each.

<a href="screenshots/23-batches-and-expiry-01.png"><img src="screenshots/23-batches-and-expiry-01.png" alt="Batches and expiry" width="900"></a>

### Expiring soon

The batches that expire within the warning period, soonest first.

<a href="screenshots/24-expiring-soon-01.png"><img src="screenshots/24-expiring-soon-01.png" alt="Expiring soon" width="900"></a>

### Low stock

Products at or below their reorder level, with the quantity left and where they sit on the shelf.

<a href="screenshots/25-low-stock-01.png"><img src="screenshots/25-low-stock-01.png" alt="Low stock" width="900"></a>

### Stock valuation

What the stock on hand is worth at cost and at retail, and the profit it would bring.

<a href="screenshots/27-stock-valuation-01.png"><img src="screenshots/27-stock-valuation-01.png" alt="Stock valuation" width="900"></a>

### Stock movements

Every change to stock (sold, received, written off, counted) with the amount, the new level and who did it.

<a href="screenshots/28-stock-movements-01.png"><img src="screenshots/28-stock-movements-01.png" alt="Stock movements" width="900"></a>

### Orders

Orders to suppliers, waiting or received. Receive against an order, print it or share it.

<a href="screenshots/29-orders-01.png"><img src="screenshots/29-orders-01.png" alt="Orders" width="900"></a>

### New order

Start an order by typing or scanning a product, choose the supplier and save.

<a href="screenshots/30-new-order-01.png"><img src="screenshots/30-new-order-01.png" alt="New order" width="900"></a>

### New direct purchase

Enter a purchase in lines (product, quantity, unit, cost, batch and expiry) plus transport and other costs. The system works out the total.

<a href="screenshots/32-new-direct-purchase-02.png"><img src="screenshots/32-new-direct-purchase-02.png" alt="New direct purchase" width="900"></a>

### Fridge log

Temperature readings for each fridge, flagged when out of range, with a warning when a reading is overdue.

<a href="screenshots/33-fridge-log-01.png"><img src="screenshots/33-fridge-log-01.png" alt="Fridge log" width="900"></a>

### Controlled drugs register

Every controlled drug received and dispensed, with who handled it and who approved it. Buyer details are hidden in this picture.

<a href="screenshots/34-controlled-drugs-register-01.png"><img src="screenshots/34-controlled-drugs-register-01.png" alt="Controlled drugs register" width="900"></a>

## People

Customers, suppliers and staff.

### Customers

Customer accounts with what each owes and their credit limit, and buttons for a statement, edit and remove. Contact details are hidden in this picture.

<a href="screenshots/35-customers-01.png"><img src="screenshots/35-customers-01.png" alt="Customers" width="900"></a>

### Suppliers

The supplier list with what the shop owes each one, and a button to record a payment. Contact details are hidden in this picture.

<a href="screenshots/36-suppliers-01.png"><img src="screenshots/36-suppliers-01.png" alt="Suppliers" width="900"></a>

### What we owe suppliers

Supplier balances by age: current, 31 to 60, 61 to 90 and over 90 days.

<a href="screenshots/37-what-we-owe-suppliers-01.png"><img src="screenshots/37-what-we-owe-suppliers-01.png" alt="What we owe suppliers" width="900"></a>

### Staff

Staff accounts with their role and sign-in status, and controls to lock an account or reset a password or PIN.

<a href="screenshots/38-staff-01.png"><img src="screenshots/38-staff-01.png" alt="Staff" width="900"></a>

## Money and reports

Expenses and reports. Each report has a chart, a table, print and Excel export.

### Expenses

Money spent by the shop, by category and how it was paid, with totals.

<a href="screenshots/39-expenses-01.png"><img src="screenshots/39-expenses-01.png" alt="Expenses" width="900"></a>

### Daily cash-up

The day's cash-up: money through the door, money taken at the counter, expenses, and money in and out.

<a href="screenshots/40-report-daily-cash-up-01.png"><img src="screenshots/40-report-daily-cash-up-01.png" alt="Daily cash-up" width="900"></a>

### Sales by day

Sales, revenue and profit by day, as a chart and a table. Every report exports to Excel.

<a href="screenshots/41-report-sales-by-day-01.png"><img src="screenshots/41-report-sales-by-day-01.png" alt="Sales by day" width="900"></a>

### Sales and profit by day, table

Each day's sales, revenue, cost, profit and margin.

<a href="screenshots/reports-sales-and-profit-by-day-table.png"><img src="screenshots/reports-sales-and-profit-by-day-table.png" alt="Sales and profit by day" width="900"></a>

### Sales by category

The share of sales by product category, and the biggest categories by amount and profit.

<a href="screenshots/42-report-sales-by-category-01.png"><img src="screenshots/42-report-sales-by-category-01.png" alt="Sales by category" width="900"></a><br>
<a href="screenshots/42-report-sales-by-category-02.png"><img src="screenshots/42-report-sales-by-category-02.png" alt="Sales by category" width="900"></a>

### Profit

Where the money from sales went (cost of goods and profit) and the profit made on each customer.

<a href="screenshots/43-report-profit-01.png"><img src="screenshots/43-report-profit-01.png" alt="Profit" width="900"></a><br>
<a href="screenshots/43-report-profit-02.png"><img src="screenshots/43-report-profit-02.png" alt="Profit" width="900"></a>

### Best sellers and dead stock

The best sellers by amount, and the products that are not selling, with the days of cover left.

<a href="screenshots/44-report-best-sellers-and-dead-stock-01.png"><img src="screenshots/44-report-best-sellers-and-dead-stock-01.png" alt="Best sellers and dead stock" width="900"></a><br>
<a href="screenshots/44-report-best-sellers-and-dead-stock-02.png"><img src="screenshots/44-report-best-sellers-and-dead-stock-02.png" alt="Best sellers and dead stock" width="900"></a>

### Expiry by month

The money in stock that will expire, month by month, and the batches that have already expired.

<a href="screenshots/45-report-expiry-by-month-01.png"><img src="screenshots/45-report-expiry-by-month-01.png" alt="Expiry by month" width="900"></a><br>
<a href="screenshots/45-report-expiry-by-month-02.png"><img src="screenshots/45-report-expiry-by-month-02.png" alt="Expiry by month" width="900"></a>

## Admin and alerts

Approvals, settings, licences, the activity log and notifications.

### Manager overrides

Every time a manager's approval was needed for a risky action, with the rule, who asked and who approved.

<a href="screenshots/46-manager-overrides-01.png"><img src="screenshots/46-manager-overrides-01.png" alt="Manager overrides" width="900"></a>

### Shop settings

The shop profile, document number letters, receipt paper and footer, and warnings and approvals. Shop name, logo and contact details are hidden in this picture.

<a href="screenshots/47-settings-shop-01.png"><img src="screenshots/47-settings-shop-01.png" alt="Shop settings" width="900"></a><br>
<a href="screenshots/47-settings-shop-02.png"><img src="screenshots/47-settings-shop-02.png" alt="Shop settings" width="900"></a><br>
<a href="screenshots/47-settings-shop-03.png"><img src="screenshots/47-settings-shop-03.png" alt="Shop settings" width="900"></a>

### Customisation

The units the shop defines for itself (box, strip, tablet and so on), where each is used, and the product categories.

<a href="screenshots/48-settings-customisation-01.png"><img src="screenshots/48-settings-customisation-01.png" alt="Customisation" width="900"></a><br>
<a href="screenshots/48-settings-customisation-02.png"><img src="screenshots/48-settings-customisation-02.png" alt="Customisation" width="900"></a><br>
<a href="screenshots/48-settings-customisation-03.png"><img src="screenshots/48-settings-customisation-03.png" alt="Customisation" width="900"></a>

### Licences

Licence and certificate tracker with expiry countdowns, renewal and attached files. Reference numbers are hidden in this picture.

<a href="screenshots/49-settings-licences-01.png"><img src="screenshots/49-settings-licences-01.png" alt="Licences" width="900"></a>

### Activity log

Who did what and when: sign-ins, sales, shift closing and more.

<a href="screenshots/50-settings-activity-log-01.png"><img src="screenshots/50-settings-activity-log-01.png" alt="Activity log" width="900"></a><br>
<a href="screenshots/50-settings-activity-log-02.png"><img src="screenshots/50-settings-activity-log-02.png" alt="Activity log" width="900"></a>

### Notifications

Everything that needs attention in one list: batches about to expire, products low in stock, anything worth a question, and new versions.

<a href="screenshots/51-notifications-01.png"><img src="screenshots/51-notifications-01.png" alt="Notifications" width="900"></a>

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
