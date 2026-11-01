# Prices, Receipts and Reports

## Scan a receipt (groceries go straight into the kitchen)
**List › 🧾 Scan receipt** → snap the receipt after shopping. A long one can be done in two photos.

**Reading it.** The Android app uses your phone's built-in text reader (Google ML Kit through Play services: free, on the phone, works offline once installed). In a web browser it falls back to Tesseract, which is set up for receipts: each line read straight across so the prices aren't dropped, only the characters receipts use, and extra magnification for small print.

**Making sense of it.** The app understands the ways real receipts are laid out:
- quantity lines like `2 @ 1.29`, above or below the item (Hannaford, Kroger, Walmart styles)
- weighed produce like `1.37 LB @ 1.54/LB`, even when the weight itself is misread (it works it out from the price)
- pack sizes in the name (`RUSSET POTATOES 5LB` → 5 lb, `EGGS 18 CT` → 1½ dozen)
- coupons, card savings and rollbacks, taken off the item above; `VOID` lines take the item back off
- store shorthand (`BNLS CHKN BRST` → chicken breast, `GV SHRD CHDR` → cheddar) and common misreads (O for 0, `:` for `.`, `SLB` for `5LB`)
- the receipt's own numbers as a cross-check: if `2 @ 1.29` sits over a line that read as 2.98, it's corrected to 2.58 and marked **check**

**Checking it.** The review screen shows every line with its amount, unit, price and where it will go ("adds to your Eggs", or "new item"). It also checks the lines against the receipt total: ✅ when they add up, ⚠️ when something seems missing or doubled. Lines marked **check** are best guesses; untick anything that isn't a grocery.

**Saving it.** With **Put these in the kitchen** on, each grocery becomes a new batch on what you already have (same food and unit) or a new item on its usual shelf, with an estimated date. Anything it covers comes off the shopping list, and every price is saved for that store. Then **Date them now** walks you through reading the real dates off the packages.

## Where is it cheapest?
- Open any item to see its **price at each store**, with the cheapest marked.
- Shopping-list rows show the **cheapest known price** and store.
- A store run shows an **estimated total** from past receipts.

## Read a date off the package
Anywhere you set a date (Restock, Set printed date, Label this shelf), tap **📷 Read it off the package**. It finds dates like `BEST BY 03/14/27`, `USE BY NOV 12 2026` or `EXP 11/27`, and picks the date type for you.

## This week
The Kitchen tab's weekly card (and **Settings › Kitchen report › This week**) shows money spent (from receipts), what got tossed and its rough cost, items used up, meals cooked, spending by day, who pitched in, and tips for cutting waste.
