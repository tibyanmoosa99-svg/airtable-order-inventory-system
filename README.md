# Kestrel: my Airtable build

Hi, I'm Moosa Tibyan Ul Haque. This is my take on the Kestrel assignment. I spent about [FILL IN] hours on it. Below I explain what I built, why I built it that way, and where I made a judgement call.

## How I set up the data

The first thing I noticed was that the sheet mixes everything together, so one customer or product is repeated over and over. I split it into seven linked tables: Suppliers, Sales (the reps), customers, Products, Orders, Order Lines and Stock Movement.

The choice I thought hardest about was Order Lines. An order can have many products, so each line gets its own record. That makes totals, stock-out and revenue easy to work out per line.

I also copy the unit price and GST % onto each line from the product, instead of looking them up live. If the list price changes next year, last year's orders should not quietly change with it.

Stock on hand is never typed in. It's the total of the stock movements, with Out movements counted as negative. The stock figure from the sheet became an Opening movement for each product.

One more decision: the rep belongs to the order, not the customer. In the data, several reps sell to the same customer, so tying a customer to one rep would be wrong.

All totals, flags and stock figures are formulas, lookups or rollups: line total and GST, order subtotal and grand total, stock on hand, the low-stock flag, overdue and days overdue, and total business per customer without cancelled orders. [CHECK that every one of these exists as built.]

## What was wrong with the data, and what I did

The export had 141 rows. After cleaning I had 64 orders and 153 order lines. I kept a log of every change in the Data Cleaning Log table, so nothing was changed silently. The main problems:

- 3 rows were exact duplicates, so I removed them.
- Customer names appeared in about 27 spellings for 12 real customers, and rep names in 9 spellings for 4 people. I merged them, and suppliers the same way.
- 10 rows had several products packed into one cell. I split those into separate lines.
- Those packed rows had no price or GST. I took them from the same product on other rows, where the price was always the same.
- Order numbers, dates, prices and quantities came in many formats (`so1008`, `₹` and `Rs.`, "4 pcs", three date styles). I turned them into clean numbers and real dates.
- Statuses had variants like "Canceled" and "Shipped". I reduced them to six: Draft, Awaiting Approval, Confirmed, Dispatched, Delivered and Cancelled.
- Some contact emails were missing, so I filled them from the same customer.
- Three orders (SO-1004, SO-1008, SO-1046) had lines with conflicting statuses.
- The stock figures disagreed between rows, and one was negative.
- Some big orders had already moved forward with no approval on record, and some payment statuses were blank.

## My assumptions

The brief said to decide and move on, so here is what I decided:

- When stock figures conflicted, I used the one from the latest order date (the lowest if two tied), and set the negative one to 0.
- Where an order's lines had different statuses, I used Awaiting Approval, since that's the safer one.
- Big orders that had already progressed are treated as approved.
- A blank payment status means Unpaid, or N/A for cancelled orders.
- Revenue is the order subtotal before GST, without cancelled orders.
- An order is overdue when it's Dispatched or Delivered, not Paid, and past its due date.
- Old dispatched and delivered lines are already marked Stock Posted, because the opening stock already takes them into account.

## The approval rule

An order over ₹1,00,000 before GST needs the founder's approval. I tried to make it hard to skip, so there are three layers:

1. An email goes to the founder when a large order is waiting.
2. The manager approves or rejects on the Approvals page, and automations move the order to Confirmed, or back to Draft.
3. A guard automation checks a flag called Approval Breach. If a large order gets to Confirmed, Dispatched or Delivered without being Approved, it is sent back to Awaiting Approval.

I can't fully lock the Approval field on the free plan. On a paid plan I'd let only the founder edit it.

## The automations and how I tested them

**Approval request.** It fires when an order is Awaiting Approval, Pending and over the limit, and sends an email through the Gmail action. [FILL IN: which order you tested and what happened.]

**Stock out on dispatch.** It runs once per order line when its order becomes Dispatched. It creates the Out movement, then ticks Stock Posted on the line. That tick matters, because otherwise a re-run would take the stock out twice. [FILL IN: your SO-1007 test and the stock before and after.]

**Low-stock alert.** It fires when a product's flag turns to Low, and the email gives the product, current stock, reorder level, supplier and lead time. It only fires when a product crosses the line, so products that were already low when I imported did not alert by themselves. [FILL IN.]

I also built a few helpers. One fills in price and GST on a new line, and two carry out the manager's approve or reject. [FILL IN.]

A small note: Airtable's own email action only reaches verified collaborators, so I used the Gmail action. In real use the alert would go to a shared warehouse mailbox.

## Interfaces and entering orders

The Sales Rep Portal shows a rep their own orders and customers, and the status of each order. It's filtered by the current user. Only one rep (Priya Nair) is linked to a real login, so that is the one I tested, and I know that filtering isn't real security. A paid plan would add proper permissions. [CHECK: describe the New Order pages as you built them.]

The Manager Dashboard shows revenue by month, revenue by rep, orders awaiting approval, overdue payments and low-stock products.

Airtable can't add several child lines inside a single form. So a rep creates the order first, then submits a simple Add Order Lines form once per line, picking the order, product and quantity. Price and GST fill in automatically.

## If Kestrel grew to 50,000 orders a year

Airtable's record limits would be a problem quickly. I'd archive old, paid orders every year, or keep the history in a data warehouse and leave only recent orders in Airtable. Order numbers would be generated automatically, and stock would use periodic closing balances instead of summing every movement ever made. I'd add proper roles for reps, warehouse, accounts and the founder. At that size I'd also think about a real database or ERP with Airtable on top.

## What isn't done

Reps still type the next order number by hand, the approval lock needs a paid plan, and I did not build the bonus items (scripting, Slack or Make, PDF invoices).
