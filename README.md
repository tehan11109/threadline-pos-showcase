# Threadline POS

A point-of-sale system for clothing shops: barcode billing, stock tracked by size and colour, cashier shifts with a counted cash drawer, SMS bills and offers, and owner reports. It runs in the browser on any counter PC.

![The billing screen, with a bill in progress](screenshots/billing.png)

> Screenshots use the built-in sample shop. Prices are in Sri Lankan rupees. The source code is private. A live demo is available on request.

---

## At the counter

Scan a barcode and the item lands on the bill. A strip shows what was scanned, its price, how many are on the bill, and how many will be left on the shelf after the sale. Products can also be found by name or tapped from the grid, filtered by Women, Men, Kids or Accessories.

| Taking payment | Sale complete |
| --- | --- |
| ![Payment by cash, card or both](screenshots/payment.png) | ![Change to hand back](screenshots/sale-complete.png) |

- Cash with quick note buttons and the change worked out, card, cash and card together, or a credit note from an earlier return.
- Discounts per item or on the whole bill. Cashiers have a limit the owner sets.
- Bills can be put on hold while a customer tries something on.
- An 80 mm receipt prints by itself. Its barcode is scanned later for returns.
- Add a mobile number and the customer can get the bill by SMS. Untick it for anyone who doesn't want it.
- Keyboard shortcuts for the busy moments: F2 pay, F4 hold, F9 bills on hold, F8 clear.

![How a barcode scanner works, with a test scan](screenshots/scanner-explained.png)

A built-in guide explains how a USB barcode scanner works. It can run a test scan with the shop's own labels, and it checks a real scanner by timing how fast the number arrives.

## Shifts and the cash drawer

Billing stays locked until a cashier starts a shift and enters the cash already in the drawer. Every bill, cash refund and void then belongs to that shift. A day cashier and a night cashier each answer for their own drawer.

| Start of shift | End of shift: a blind count |
| --- | --- |
| ![Entering the starting cash](screenshots/start-shift.png) | ![Counting notes and coins](screenshots/end-shift-count.png) |

At the end, the cashier counts each note and coin without seeing what the system expects, so the count can't be copied from the screen. Then the report shows whether the drawer matches, is short, or is over.

![Shift report: the drawer matches](screenshots/shift-report.png)

| Every shift at a glance | Printed shift report |
| --- | --- |
| ![The owner's list of shifts](screenshots/shifts.png) | <img src="screenshots/shift-report-print.png" alt="80 mm shift report" width="300"> |

## Products and stock

Add a product once, tick its sizes and colours, and every combination gets its own barcode and stock count. Labels print on a label-printer roll or an A4 sticker sheet.

Each size or colour can have its own price and its own cost. The margin and the profit in rupees are worked out for every one, and only the owner sees them.

![A product's sizes and colours, each with its own price, cost and margin](screenshots/product-variants.png)

| Products | Stock |
| --- | --- |
| ![Product list](screenshots/products.png) | ![Stock levels and recent changes](screenshots/stock.png) |

Stock is received and counted by scanning. Every change is logged: opening stock, sale, return, delivery, correction and void. Items running low are listed for reordering.

![Categories, sizes and colours, all editable](screenshots/categories-sizes.png)

## Text messages

Customers are saved automatically when a mobile number is added at payment. The shop can text them their bill after they pay, and send an offer to everyone on the list.

![Messages: offers, customers and everything sent](screenshots/messages.png)

- Every text is listed with who got it, and why if it failed.
- Anyone who doesn't want offers can be unticked.
- The cost in SMS is shown before an offer goes out. If the credit runs out halfway, sending pauses. Top up and press Continue, and nobody gets the text twice.

The owner connects the shop's own [Notify.lk](https://www.notify.lk) account from Settings, with the steps on the screen and a test button. SMS is optional and off until then.

![Connecting SMS in Settings](screenshots/sms-settings.png)

## For the owner

![The Today dashboard](screenshots/today.png)

The *Today* page compares sales with the same day last week and splits them by payment type. It also shows the last 14 days, best sellers, and the value of stock on the shelves.

![Reports for any date range](screenshots/reports.png)

Reports cover any date range:
- net sales, profit and discounts;
- busiest hours and best sellers;
- sales by category, by size and by cashier;
- a CSV export for the accountant.

| Settings | Receipt |
| --- | --- |
| ![Shop details, staff and fonts](screenshots/settings.png) | <img src="screenshots/receipt.png" alt="80 mm receipt" width="300"> |

- Two roles: the **owner** sees everything; a **cashier** bills, takes returns and sees their own sales.
- Returns and exchanges are found by scanning the receipt. The customer gets cash back or a credit note, and the system never refunds more than was sold.
- Settings cover shop details, receipt text, currency, tax and the bill prefix. There's a choice of five typefaces, one-click backups, and a **Start fresh** button to clear test data before opening day.

![Sign in](screenshots/sign-in.png)

---

## Built with

Next.js (App Router, Server Actions), React, Tailwind CSS, Drizzle ORM and SQLite (libSQL / Turso), with EAN-13 barcodes. It deploys to Vercel with an online database, or runs on a single PC with a local database file. A desktop app version is planned.

## Get it for your shop

The source code isn't public. For a demo or a licence for your shop, open an issue on this repository.
