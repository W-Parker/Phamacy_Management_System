# Pharmacy Management System

**One system for the counter, the stock room and the owner's office.**
Sell faster, never lose track of stock or expiry dates, and see how the shop is really doing, from any screen in the shop.

> The pictures on this page show the system with **demo data**. The source code is private.
> The system is not downloaded from this page: see [How to get it](#how-to-get-it).

<img src="screenshots/01-dashboard-greeting-and-needs-your-attention.png" alt="The dashboard: what needs attention, today's sales, and sales through the day">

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
| Lost data, no internet | It runs on the shop's own computer, so selling does not depend on the internet, and backups are made every hour. |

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
- Backups every hour, locked with a passphrase, with cloud and email copies as options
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

The owner's view: how the shop is doing, and what needs attention, without being in the shop.

### See the whole shop at a glance

The owner knows how the day is going, and what is about to cost money, without standing in the shop. Expiring batches, low stock, overdue customers and short cash drawers show up before they turn into losses, and each one wears a label (very urgent, urgent, soon or heads up) so the worst problems come first.

<a href="screenshots/01-dashboard-greeting-and-needs-your-attention.png"><img src="screenshots/01-dashboard-greeting-and-needs-your-attention.png" alt="greeting and needs your attention" width="900"></a>

### One page, every number the owner needs

Sales, stock, money owed and expiry risk are tied together, so decisions come from facts instead of guesses.

**The day's takings are known as they happen, hour by hour, and so is how customers paid**

<a href="screenshots/02-dashboard-today-so-far-and-sales-through-the-day.png"><img src="screenshots/02-dashboard-today-so-far-and-sales-through-the-day.png" alt="today so far and sales through the day" width="900"></a>

**The last week, the state of the stock and each seller's own day show whether the shop is on track**

<a href="screenshots/03-dashboard-last-seven-days-stock-health-and-your-day.png"><img src="screenshots/03-dashboard-last-seven-days-stock-health-and-your-day.png" alt="last seven days stock health and your day" width="900"></a>

**The last two weeks against the two before, and what was bought, sold and earned, side by side**

<a href="screenshots/04-dashboard-performance-and-bought-sold-profit-totals.png"><img src="screenshots/04-dashboard-performance-and-bought-sold-profit-totals.png" alt="performance and bought sold profit totals" width="900"></a>

**Sales, profit and stock bought month by month, and how much of every shilling sold is profit**

<a href="screenshots/05-dashboard-sold-profit-and-stock-bought-each-month.png"><img src="screenshots/05-dashboard-sold-profit-and-stock-bought-each-month.png" alt="sold profit and stock bought each month" width="900"></a>

**Every month in figures, and when the stock was bought, show where the money went**

<a href="screenshots/06-dashboard-every-month-in-figures-and-when-stock-was-bought.png"><img src="screenshots/06-dashboard-every-month-in-figures-and-when-stock-was-bought.png" alt="every month in figures and when stock was bought" width="900"></a>

**Good days and slow days are plain to see, with the day's money and the credit beside them**

<a href="screenshots/07-dashboard-sales-on-each-day-money-in-and-credit.png"><img src="screenshots/07-dashboard-sales-on-each-day-money-in-and-credit.png" alt="sales on each day money in and credit" width="900"></a>

**The owner sees which products and which staff bring in the money, and how much of it is profit**

<a href="screenshots/08-dashboard-share-of-sales-by-category-staff-and-cost.png"><img src="screenshots/08-dashboard-share-of-sales-by-category-staff-and-cost.png" alt="share of sales by category staff and cost" width="900"></a>

**Busy weekdays and the most profitable categories guide what to stock and when**

<a href="screenshots/09-dashboard-sales-by-weekday-and-profit-by-category.png"><img src="screenshots/09-dashboard-sales-by-weekday-and-profit-by-category.png" alt="sales by weekday and profit by category" width="900"></a>

**The money sitting in stock is known, with the risk inside it and the time left before it expires**

<a href="screenshots/10-dashboard-value-of-stock-stock-levels-and-time-to-expiry.png"><img src="screenshots/10-dashboard-value-of-stock-stock-levels-and-time-to-expiry.png" alt="value of stock stock levels and time to expiry" width="900"></a>

**Where the money is tied up, and which best sellers will run out first**

<a href="screenshots/11-dashboard-money-tied-up-and-what-will-run-out-first.png"><img src="screenshots/11-dashboard-money-tied-up-and-what-will-run-out-first.png" alt="money tied up and what will run out first" width="900"></a>

**What is owed to the shop, what the shop owes, and where the money went**

<a href="screenshots/12-dashboard-money-owed-spending-and-products-by-kind.png"><img src="screenshots/12-dashboard-money-owed-spending-and-products-by-kind.png" alt="money owed spending and products by kind" width="900"></a>

**The next batches to expire are known weeks ahead, so action can be taken in time**

<a href="screenshots/13-dashboard-expiring-soon-list.png"><img src="screenshots/13-dashboard-expiring-soon-list.png" alt="expiring soon list" width="900"></a>

**The whole list is there, soonest first, down to the batches that are months away**

<a href="screenshots/14-dashboard-expiring-soon-the-rest-of-the-list.png"><img src="screenshots/14-dashboard-expiring-soon-the-rest-of-the-list.png" alt="expiring soon the rest of the list" width="900"></a>

**What is about to run out is known before a customer asks for it**

<a href="screenshots/15-dashboard-running-low-list.png"><img src="screenshots/15-dashboard-running-low-list.png" alt="running low list" width="900"></a>

**Money in stock that will expire month by month, so the loss can be seen coming**

<a href="screenshots/16-dashboard-money-in-stock-that-will-expire-by-month.png"><img src="screenshots/16-dashboard-money-in-stock-that-will-expire-by-month.png" alt="money in stock that will expire by month" width="900"></a>

**The best sellers and the products that earn the most show what is worth stocking more of**

<a href="screenshots/17-dashboard-best-sellers-and-top-earners.png"><img src="screenshots/17-dashboard-best-sellers-and-top-earners.png" alt="best sellers and top earners" width="900"></a>

**Products that lose money or sit unsold are caught before they eat the profit**

<a href="screenshots/18-dashboard-products-making-a-loss-and-not-moving.png"><img src="screenshots/18-dashboard-products-making-a-loss-and-not-moving.png" alt="products making a loss and not moving" width="900"></a>

**Sales with no buying price are flagged, so the profit figures can be trusted**

<a href="screenshots/19-dashboard-sold-with-no-buying-price.png"><img src="screenshots/19-dashboard-sold-with-no-buying-price.png" alt="sold with no buying price" width="900"></a>

## Selling

Every sale, payment, return and debt recorded correctly, so the money in the drawer matches the books.

### A fast counter with fewer mistakes

Customers are served quickly and every sale is recorded correctly the first time, so the stock and the money always agree.

<a href="screenshots/20-selling-point-of-sale-retail.png"><img src="screenshots/20-selling-point-of-sale-retail.png" alt="point of sale retail" width="900"></a>

### Wholesale customers served properly

Bulk buyers get wholesale prices, with delivery or credit when needed, without a second system or a paper book.

<a href="screenshots/21-selling-point-of-sale-wholesale.png"><img src="screenshots/21-selling-point-of-sale-wholesale.png" alt="point of sale wholesale" width="900"></a>

### A complete and honest record of every sale

The owner can always say how much was sold, how it was paid and who sold it, for any day or period.

<a href="screenshots/22-selling-sales-totals-and-how-it-was-paid.png"><img src="screenshots/22-selling-sales-totals-and-how-it-was-paid.png" alt="sales totals and how it was paid" width="900"></a><br>
<a href="screenshots/23-selling-sales-retail-vs-wholesale-and-by-staff.png"><img src="screenshots/23-selling-sales-retail-vs-wholesale-and-by-staff.png" alt="sales retail vs wholesale and by staff" width="900"></a><br>
<a href="screenshots/24-selling-sales-list-of-all-sales.png"><img src="screenshots/24-selling-sales-list-of-all-sales.png" alt="sales list of all sales" width="900"></a>

### Credit that is followed up, not forgotten

Debts turn back into money instead of losses, because the shop always knows who owes, how much and for how long.

<a href="screenshots/25-selling-customers-who-owe.png"><img src="screenshots/25-selling-customers-who-owe.png" alt="customers who owe" width="900"></a>

### Returns that cannot be abused

Every return is tied to a receipt, a reason and a person, so refunds stay honest and the stock stays correct.

<a href="screenshots/26-selling-credit-notes-returns.png"><img src="screenshots/26-selling-credit-notes-returns.png" alt="credit notes returns" width="900"></a>

### Old debts are not mixed up with today's sales

Money received for old credit is kept apart from the day's sales, so the daily figures stay true.

<a href="screenshots/27-selling-old-debts-cleared.png"><img src="screenshots/27-selling-old-debts-cleared.png" alt="old debts cleared" width="900"></a>

### Proper paperwork without the paper chase

Invoices, quotations and delivery notes are numbered and traceable, so nothing is lost and customers see a professional shop.

<a href="screenshots/28-selling-documents.png"><img src="screenshots/28-selling-documents.png" alt="documents" width="900"></a>

### Credit customers get a proper invoice

An invoice becomes a sale in one step when the customer comes to collect, with no retyping and no mistakes.

<a href="screenshots/29-selling-invoices.png"><img src="screenshots/29-selling-invoices.png" alt="invoices" width="900"></a>

### Prices agreed before the sale

A customer can be quoted in advance, with a date until which the price holds, so nobody is surprised at the counter.

<a href="screenshots/30-selling-proforma-invoices.png"><img src="screenshots/30-selling-proforma-invoices.png" alt="proforma invoices" width="900"></a>

### Proof of what was delivered

Every delivery is recorded and signed for, so a dispute with a supplier can be settled with evidence.

<a href="screenshots/31-selling-goods-received-notes.png"><img src="screenshots/31-selling-goods-received-notes.png" alt="goods received notes" width="900"></a>

### Cash that can be accounted for

Each seller counts the drawer at the start and the end of a shift, so a shortage is seen the same day and traced to a shift, not discovered weeks later.

<a href="screenshots/32-selling-shifts-and-cash-drawer.png"><img src="screenshots/32-selling-shifts-and-cash-drawer.png" alt="shifts and cash drawer" width="900"></a>

### Customers can pay the way they already do

Mobile money is recorded beside cash and credit, so every kind of payment is accounted for.

<a href="screenshots/33-selling-mobile-money-requests.png"><img src="screenshots/33-selling-mobile-money-requests.png" alt="mobile money requests" width="900"></a>

### Customers hear from the shop

Receipts, invoices and payment reminders can be sent to customers by WhatsApp or email, and the shop can see what was sent and whether it arrived.

<a href="screenshots/34-selling-messages-sent.png"><img src="screenshots/34-selling-messages-sent.png" alt="messages sent" width="900"></a>

### The end of the day in minutes

The owner gets the whole day in one place: what was sold, how it was paid, and what each seller must hand over, so closing the day is quick and fair.

<a href="screenshots/35-selling-day-summary-whole-shop.png"><img src="screenshots/35-selling-day-summary-whole-shop.png" alt="day summary whole shop" width="900"></a><br>
<a href="screenshots/36-selling-day-summary-sellers-side-by-side.png"><img src="screenshots/36-selling-day-summary-sellers-side-by-side.png" alt="day summary sellers side by side" width="900"></a><br>
<a href="screenshots/37-selling-day-summary-seller-takings-and-cash-drawer.png"><img src="screenshots/37-selling-day-summary-seller-takings-and-cash-drawer.png" alt="day summary seller takings and cash drawer" width="900"></a>

## Products and stock

Stock is a pharmacy's biggest investment. These pages protect it from expiry, shortage and loss.

### A product list the whole shop can trust

Every product has its price, packaging and stock in one place, so the counter and the stock room work from the same facts.

<a href="screenshots/38-stock-all-products.png"><img src="screenshots/38-stock-all-products.png" alt="all products" width="900"></a>

### New products added correctly, once

A product is registered together with its units, prices and first batch, so it can be sold properly from the first day.

<a href="screenshots/39-stock-add-a-product-form.png"><img src="screenshots/39-stock-add-a-product-form.png" alt="add a product form" width="900"></a>

### The right price every time

Attendants quote the correct retail or wholesale price for each unit, which protects margins and ends arguments at the counter.

<a href="screenshots/40-stock-product-prices.png"><img src="screenshots/40-stock-product-prices.png" alt="product prices" width="900"></a>

### Never be surprised by stock

Products that are out, running low or about to expire are known at a glance, so the shop reorders in time and customers do not walk away empty-handed.

<a href="screenshots/41-stock-levels-shelf-health-and-categories.png"><img src="screenshots/41-stock-levels-shelf-health-and-categories.png" alt="levels shelf health and categories" width="900"></a><br>
<a href="screenshots/42-stock-levels-batches-expiring-month-by-month.png"><img src="screenshots/42-stock-levels-batches-expiring-month-by-month.png" alt="levels batches expiring month by month" width="900"></a><br>
<a href="screenshots/43-stock-levels-every-product-list.png"><img src="screenshots/43-stock-levels-every-product-list.png" alt="levels every product list" width="900"></a>

### Stock understood by category

Seeing stock by category shows where the money is tied up and where the shelves are thin.

<a href="screenshots/44-stock-levels-by-category-grouped-list.png"><img src="screenshots/44-stock-levels-by-category-grouped-list.png" alt="levels by category grouped list" width="900"></a>

### Expiry dates under control

Every batch is tracked, so the oldest stock is sold first and expired medicine is found and removed instead of staying on the shelf.

<a href="screenshots/45-stock-batches-and-expiry.png"><img src="screenshots/45-stock-batches-and-expiry.png" alt="batches and expiry" width="900"></a>

### Act before medicine expires

The batches closest to their expiry date are listed soonest first, which leaves time to sell them before the money is lost.

<a href="screenshots/46-stock-expiring-soon.png"><img src="screenshots/46-stock-expiring-soon.png" alt="expiring soon" width="900"></a>

### Reorder before the shelf is empty

Products at their reorder level are listed with how much is short, so orders are placed before sales are lost.

<a href="screenshots/47-stock-low-stock.png"><img src="screenshots/47-stock-low-stock.png" alt="low stock" width="900"></a>

### Know what the stock is worth

The shop's biggest asset is measured, not guessed: its value at cost, its value at selling price, and the profit it should bring.

<a href="screenshots/48-stock-valuation.png"><img src="screenshots/48-stock-valuation.png" alt="valuation" width="900"></a>

### Every missing tablet can be traced

Each change to the stock is recorded with who made it and when, so differences are explained instead of argued over.

<a href="screenshots/49-stock-movements.png"><img src="screenshots/49-stock-movements.png" alt="movements" width="900"></a>

### Ordering from suppliers made orderly

Orders are recorded and received against what was asked for, so what was ordered can be checked against what arrived.

<a href="screenshots/50-stock-orders-to-suppliers.png"><img src="screenshots/50-stock-orders-to-suppliers.png" alt="orders to suppliers" width="900"></a>

### Orders prepared quickly

Orders are built from the shop's own product list, so they are quick to make and easy to check later.

<a href="screenshots/51-stock-new-order.png"><img src="screenshots/51-stock-new-order.png" alt="new order" width="900"></a>

### Every purchase on record

Stock bought without an order is recorded with its supplier, its invoice and what is still owed, so no purchase goes unrecorded.

<a href="screenshots/52-stock-direct-purchases-list.png"><img src="screenshots/52-stock-direct-purchases-list.png" alt="direct purchases list" width="900"></a>

### Medicines that must stay cold are protected

Temperatures are logged and out-of-range readings are flagged, which protects the stock and gives proof of care if an inspector asks.

<a href="screenshots/53-stock-fridge-temperature-log.png"><img src="screenshots/53-stock-fridge-temperature-log.png" alt="fridge temperature log" width="900"></a>

### Ready for the inspector

Every controlled drug in and out is recorded with who handled it and who approved it, and mistakes are corrected on the record, never erased.

<a href="screenshots/54-stock-controlled-drugs-register.png"><img src="screenshots/54-stock-controlled-drugs-register.png" alt="controlled drugs register" width="900"></a>

## People

Customers, suppliers and staff: who owes, who is owed, and who did what.

### Know the customers and what they owe

Each customer has an account with a credit limit and a statement, so credit is given with confidence and followed up.

<a href="screenshots/55-people-customers.png"><img src="screenshots/55-people-customers.png" alt="customers" width="900"></a>

### Know what the shop owes

Supplier balances are kept up to date, so payments can be planned and no supplier is forgotten.

<a href="screenshots/56-people-suppliers.png"><img src="screenshots/56-people-suppliers.png" alt="suppliers" width="900"></a>

### Supplier debts by age

Old debts stand out, so the shop can pay on time and keep good terms with its suppliers.

<a href="screenshots/57-people-what-we-owe-suppliers.png"><img src="screenshots/57-people-what-we-owe-suppliers.png" alt="what we owe suppliers" width="900"></a>

### The right people do the right things

Each person has their own account and role, so every action carries a name and sensitive tasks stay with the right people.

<a href="screenshots/58-people-staff-accounts.png"><img src="screenshots/58-people-staff-accounts.png" alt="staff accounts" width="900"></a>

## Money and reports

The numbers that show whether the shop is really making money.

### The real profit, not just the sales

Expenses are recorded beside sales, so the shop knows what it actually makes after rent, salaries and other costs.

<a href="screenshots/59-money-expenses.png"><img src="screenshots/59-money-expenses.png" alt="expenses" width="900"></a>

### Close the day with confidence

The day's cash is reconciled with what was sold and spent, so the owner knows the money in hand is the money that should be there.

<a href="screenshots/60-money-report-daily-cash-up.png"><img src="screenshots/60-money-report-daily-cash-up.png" alt="report daily cash up" width="900"></a>

### See what is working

Sales and profit, day by day, show the good days and the slow ones, so the owner can plan instead of guess.

<a href="screenshots/61-money-report-sales-by-day-chart.png"><img src="screenshots/61-money-report-sales-by-day-chart.png" alt="report sales by day chart" width="900"></a>

### Know which categories earn the most

The shop learns where its sales and its profit really come from, and where to put its money.

<a href="screenshots/62-money-report-sales-by-category-share.png"><img src="screenshots/62-money-report-sales-by-category-share.png" alt="report sales by category share" width="900"></a><br>
<a href="screenshots/63-money-report-sales-by-category-table.png"><img src="screenshots/63-money-report-sales-by-category-table.png" alt="report sales by category table" width="900"></a>

### Profit, not just turnover

The owner sees how much of each sale is cost and how much is profit, and which customers are worth the most.

<a href="screenshots/64-money-report-profit-where-the-money-went.png"><img src="screenshots/64-money-report-profit-where-the-money-went.png" alt="report profit where the money went" width="900"></a><br>
<a href="screenshots/65-money-report-profit-by-customer.png"><img src="screenshots/65-money-report-profit-by-customer.png" alt="report profit by customer" width="900"></a>

### Stock what sells, stop buying what does not

Best sellers and items that sit unsold, with the days of cover left, stop money from being tied up in slow stock.

<a href="screenshots/66-money-report-best-sellers.png"><img src="screenshots/66-money-report-best-sellers.png" alt="report best sellers" width="900"></a><br>
<a href="screenshots/67-money-report-stock-days-of-cover.png"><img src="screenshots/67-money-report-stock-days-of-cover.png" alt="report stock days of cover" width="900"></a>

### Expiry risk in shillings

The value of the stock that will expire in each coming month is known in advance, so action can start early.

<a href="screenshots/68-money-report-expiry-by-month-chart.png"><img src="screenshots/68-money-report-expiry-by-month-chart.png" alt="report expiry by month chart" width="900"></a><br>
<a href="screenshots/69-money-report-expiry-by-month-batches.png"><img src="screenshots/69-money-report-expiry-by-month-batches.png" alt="report expiry by month batches" width="900"></a>

## Admin and alerts

Control, accountability and early warning.

### Risky actions need a manager

Large discounts, near-expiry sales and cash refunds need a manager's approval and leave a record, which keeps the shop honest and the owner informed.

<a href="screenshots/70-admin-manager-overrides.png"><img src="screenshots/70-admin-manager-overrides.png" alt="manager overrides" width="900"></a>

### The system follows the shop's own rules

Receipts, document numbers, warnings and approval limits are set to suit the shop, not the other way round.

<a href="screenshots/71-admin-settings-shop-profile.png"><img src="screenshots/71-admin-settings-shop-profile.png" alt="settings shop profile" width="900"></a><br>
<a href="screenshots/72-admin-settings-documents-and-warnings.png"><img src="screenshots/72-admin-settings-documents-and-warnings.png" alt="settings documents and warnings" width="900"></a><br>
<a href="screenshots/73-admin-settings-approvals-and-things-to-watch.png"><img src="screenshots/73-admin-settings-approvals-and-things-to-watch.png" alt="settings approvals and things to watch" width="900"></a>

### Sells the way the shop really sells

The shop defines its own units (box, strip, tablet), so every product is received and sold the way it is actually handled.

<a href="screenshots/74-admin-settings-units.png"><img src="screenshots/74-admin-settings-units.png" alt="settings units" width="900"></a><br>
<a href="screenshots/75-admin-settings-units-and-categories.png"><img src="screenshots/75-admin-settings-units-and-categories.png" alt="settings units and categories" width="900"></a><br>
<a href="screenshots/76-admin-settings-product-categories.png"><img src="screenshots/76-admin-settings-product-categories.png" alt="settings product categories" width="900"></a>

### Never miss a renewal

Licences and certificates are tracked with countdowns to expiry, so the shop is not caught trading on an expired licence.

<a href="screenshots/77-admin-settings-licences.png"><img src="screenshots/77-admin-settings-licences.png" alt="settings licences" width="900"></a>

### A full trail of who did what

Sign-ins and important actions are logged with the time and the person, which protects honest staff and discourages misuse.

<a href="screenshots/78-admin-activity-log.png"><img src="screenshots/78-admin-activity-log.png" alt="activity log" width="900"></a><br>
<a href="screenshots/79-admin-activity-log-more-entries.png"><img src="screenshots/79-admin-activity-log-more-entries.png" alt="activity log more entries" width="900"></a>

### Nothing important is missed

Expiring batches, low stock and anything worth a question are gathered in one list, so the owner does not have to go looking for problems.

<a href="screenshots/80-admin-notifications.png"><img src="screenshots/80-admin-notifications.png" alt="notifications" width="900"></a>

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
