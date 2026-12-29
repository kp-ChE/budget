# Manny: questions and answers

Manny is an app for Mac and Windows for seeing where your money goes. You bring in files from your bank and card, and it sorts your spending, tracks a monthly budget, finds your subscriptions and estimates your net worth. Everything stays on your computer.

**Jump to:** [Installing](#installing) · [Getting started](#getting-started) · [Importing](#importing-your-money) · [Categories and rules](#categories-and-rules) · [Budget](#the-budget) · [Bills and subscriptions](#bills-and-subscriptions) · [Shopping list](#shopping-list-and-receipts) · [Net worth and the future](#net-worth-and-the-future) · [Investments](#investments) · [Your data and privacy](#your-data-and-privacy) · [Updating and removing](#updating-and-removing) · [Problems and bug reports](#when-something-looks-wrong)

---

## Installing

### Which file do I download?
Open the **Releases** page of this repository and pick the file for your computer from the newest release:

| Your computer | Download |
|---|---|
| Mac with Apple silicon (M1, M2, M3, M4 or newer) | **Budget-Mac-AppleSilicon.dmg** |
| Mac with an Intel processor | **Budget-Mac-Intel.dmg** |
| Windows 10 or 11 PC | **Budget-Windows-Setup.exe** |

Macs need macOS 12 (Monterey) or newer.

### How do I know which Mac I have?
Choose **Apple menu → About This Mac**. If it lists a **Chip** such as "Apple M2", get the Apple silicon download. If it lists a **Processor** such as "Intel Core i5", get the Intel download.

### How do I install it on a Mac?
1. Open the **.dmg** file you downloaded.
2. Drag **Manny** onto the **Applications** folder in the window that opens.
3. Eject the Manny disk in Finder's sidebar.
4. Open Manny from your Applications folder.

### My Mac says it "can't be opened" or "Apple could not verify" it. What do I do?
That's expected the first time. Manny isn't sold through Apple, so it isn't notarized, and macOS asks you to confirm you trust it. You only do this once.

**macOS 15 (Sequoia) and newer**
1. Try to open Manny. When the warning appears, choose **Done** (not Move to Trash).
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the message about Manny and choose **Open Anyway**.
4. Confirm with your password or Touch ID, then choose **Open**.

**macOS 12 to 14**
1. In Applications, Control-click (or right-click) **Manny** and choose **Open**.
2. Choose **Open** again in the warning.

### My Mac says the app "is damaged and can't be opened."
This happens if the download was flagged in a way the steps above don't clear. Open **Terminal** and run this, then open Manny again:

```
xattr -dr com.apple.quarantine /Applications/Manny.app
```

If it still won't open, check you downloaded the right file for your Mac's chip.

### How do I install it on Windows?
1. Open **Budget-Windows-Setup.exe**.
2. If Windows shows **"Windows protected your PC"**, choose **More info**, then **Run anyway**. This appears because Manny isn't sold through Microsoft. You only see it once.
3. Manny installs by itself (no administrator password needed) and opens when it's done. It adds Manny to the Start menu and the desktop.

### Is the Windows version the same as the Mac one?
Yes. It's the same app with the same pages and features, and your data file works on either. The only differences are the usual ones between a Mac and a PC, like using **Ctrl** where a Mac uses **Command**.

### Do I need an account, a subscription or an internet connection?
No account and no subscription. The app works offline. An account is only for sending bug reports straight from Manny, which is optional. It only uses the internet to look up stock prices if you track investments, to send bug reports if you connect it for that, and for the optional extras in **Ask Manny**: downloading its models, and searching the web when you turn **Web** on. Ask Manny also needs the free [Ollama](https://ollama.com) app.

---

## Getting started

### What should I do first?
1. **Try the sample data** if you want to look around first: go to **Import** and choose **Try it with sample data**. You can remove it later from **Import → Past imports**.
2. **Import your real files.** Start with a credit card and your checking account (see [Importing](#importing-your-money)). The checking account is what shows your paychecks, so income only appears once you import it.
3. **Check the Transactions page.** The number beside **Transactions** in the sidebar is how many still need a category. Fix those, and let the app make rules for you.
4. **Set your budget month** in **Settings** to the day your card statement starts.
5. **Set a budget** on the **Budget** page. **Fill in from my last 3 months** is the quickest start.
6. **Enter your paycheck** under **Accounts & net worth → Your typical paycheck → Edit**, so take-home pay and the forecast use your numbers.

### What is each page for?
The sidebar is grouped by time:

| Section | Page | What it shows |
|---|---|---|
| **Now** | Overview | This month at a glance: safe to spend, where it went, cash flow, spending pace, what's coming up, and anything worth a look. |
| | Budget | Your monthly limits per category, how much is left, and the 50/30/20 check. |
| | Bills & subscriptions | Charges that repeat, what they cost a month, and what's due next. |
| | Shopping list | What to buy and about what it will cost, from prices on receipts you scan. |
| **Past** | Transactions | Every transaction: search, filter, edit, split, hide or export. |
| | Reports | Spending by month, savings rate, category heat map, a spending calendar, top merchants and more. |
| **Future** | Accounts & net worth | What you own and owe, your paycheck, and a year-by-year net worth estimate with what-if sliders. |
| | Goals | Things you're saving for, and how close you are. |
| **Money** | E*TRADE | Investments and high-yield savings, with delayed market prices. |
| | Auto-sort rules | Rules that set a category or a clean name for matching transactions. |
| | Import | Bring in files, and remove past imports. |
| | Settings | Appearance, budget month, backups, and categories. |
| **Learn** | Ask Manny | Ask questions about your own money in plain words, with a model that runs on your computer. |
| | Library | Short, plain-language articles on budgeting, saving and investing, plus notes and files Ask Manny makes for you. |

### Can I change between light and dark mode?
Yes: **Settings → Appearance**. **Automatic** follows your Mac or Windows setting.

---

## Importing your money

### Which files can it read?
CSV, Excel (XLSX, XLS, Numbers-exported sheets), QFX, OFX, QBO, QIF, TSV, JSON and PDF statements. Most banks and cards offer at least one of these under "Download" or "Export" on their activity page. CSV is usually the best choice.

### How do I import?
Go to **Import** and drop the files on the box, or select it to browse. You can drop several files at once. The app shows you what it found before anything is saved.

### How do I get my American Express activity?
1. Sign in at americanexpress.com and open **Statements & Activity**.
2. Pick a date range and choose **Download**.
3. Choose **CSV**, and check **Include all additional transaction details** if it's offered. That brings Amex's own categories along, so more of your spending is sorted for you.
4. Drop the file on the Import page.

Do this for each card.

### Other banks and cards?
They work too. The app looks at the file's columns and works out which is the date, description and amount. It also works out whether positive numbers mean a charge (as on Amex and Discover) or money coming in (as on most banks). If it isn't sure, it asks you to check before importing.

### Will I get duplicates if I import overlapping dates?
No. Transactions already in the app are skipped, so you can download "the last 90 days" every time without worrying.

### I imported the wrong file. How do I undo it?
**Import → Past imports**, then **Remove** beside that file. Its transactions go too.

### Can I add a cash purchase by hand?
Yes: **Transactions → Add transaction**.

---

## Categories and rules

### How does it decide a category?
In this order: your own rules, then the card's own category (if the file has one), then a list of well-known merchants and keywords. Anything it can't place goes into **Uncategorized**, and the sidebar shows how many are waiting.

### How do I fix a category?
Select the transaction on the **Transactions** page and pick a new category. The app then asks whether to sort that merchant the same way from now on (and change its other transactions too). Say **Yes** and it makes a rule for you.

### What are auto-sort rules?
"If the description contains this text, set this category" (and optionally rename it or hide it). Rules run on every import. Manage them on **Auto-sort rules**, and use **Re-apply to all** after changing one.

### Can I split one purchase across categories?
Yes. Open the transaction and split it, for example a Target run that's part groceries and part household.

### Why don't card payments or transfers count as spending?
Paying off your card, or moving money to savings, isn't spending: the purchases themselves were already counted. Those go in **Transfer** categories, which are left out of spending and income. The **Transfers with no match** filter on Transactions shows transfers where the other side hasn't been imported yet.

### What does "Paid back" mean?
For things someone repays you for, such as work expenses. They aren't counted as spending, and the repaid part of your paycheck isn't counted as income. The Budget page shows which paychecks paid you back. A deposit can be part pay and part payback, or all payback.

### Can I hide a transaction without deleting it?
Yes. Hidden transactions stay in the list (use the **Hidden** filter to see them) but don't count anywhere.

### Can I add, rename or remove categories?
Yes, in **Settings → Categories**. Each has a group and a type: **Need**, **Want**, **Income**, **Transfer** or **Paid back**. Needs and wants feed the 50/30/20 check.

---

## The budget

### When does a budget month start?
By default on the 15th, to match a typical card statement, so "October" runs Oct 15 to Nov 14. Change the day in **Settings → Budget month**. Everything that says "this month" follows it.

### What is "Safe to spend"?
On the Overview: your usual income, minus what you've spent so far this budget month, the bills still to come, and your goal contributions. It also shows that as a daily amount until the month ends, so you can see at a glance whether a purchase fits.

### How do I set a budget quickly?
On **Budget**, choose **Fill in from my last 3 months**, then adjust. **Simple view** hides the detail if you only want the totals.

### I went over in one category. Can I move money from another?
Yes. On the Budget page, choose **Cover** next to the category. You can take money from any flexible or yearly category with some left, but not from fixed costs, because that money is for bills. The move only applies to that month.

### What are fixed costs?
Costs you can't change this month, like rent. Check them and they stay out of the warning colors, so the budget highlights what you *can* change.

### If I change a budget, do past months change too?
No. A change applies from the month you're viewing onward. Past months keep the budget they had.

### What is the 50/30/20 check?
A common guideline: about 50% of take-home pay on needs, 30% on wants and 20% on savings. The Budget page shows how your month compares.

### Can I keep different versions of my budget?
Yes. Under **Accounts & net worth → Saved budgets** you can save as many versions as you like and load one later. Loading replaces your current budgets, savings plan, pay and sliders, so save first if you want to keep them.

---

## Bills and subscriptions

### How does it find subscriptions?
It looks for charges from the same place at a regular rhythm (weekly, monthly, yearly and so on), and recognizes common services by name. Ones it's sure of are listed; ones that only *might* be subscriptions are listed separately and aren't counted until you add them.

### A subscription is marked active, but I cancelled it.
Use the status button beside it. Your choice sticks, even if an old charge would suggest otherwise. Select a name to change its price or how often it bills.

### Can I add one it missed?
Yes, add it by hand on **Bills & subscriptions**.

---

## Shopping list and receipts

### How do I scan a receipt?
Go to **Shopping list → Scan a receipt** and pick a photo or PDF, or drop it on the page. Manny reads the items and prices, then shows them for you to check before anything is saved. Names you fix are remembered. Lay the receipt flat in good light and fill the picture. For a long one, take a few photos that overlap a little and pick them together, top part first.

### How do I put my weekly or monthly items on the list?
Open the Shopping list and choose **Add from another list**, or open the weekly or monthly list and choose **Send to Shopping list**. Everything that isn't on the list yet is checked, so uncheck what you don't need this time. The items stay on the list they came from.

### Do I have to type in every item?
No. Under **Add items**, **Groceries** has several hundred common foods and household things, sorted by aisle. Search or browse, and add what you need. They don't come with prices. For anything that isn't there, type its name to make your own.

### How do I change a price?
Click the price on the list, or **Add price** if there isn't one. You can also change the name, aisle, store, and whether it's priced each or by the pound. **Prices so far** lists every price for that item, so you can fix or remove an old one.

### What are essentials?
What you always buy, weekly, monthly or quarterly. Add them on the **Shopping list** page, or tell Manny, like "make these my weekly essentials". For something you swap, like "any protein", give it choices and pick one each time. **Start weekly shop** puts the weekly ones on your list, plus any monthly or quarterly ones that are due. The page shows about what they cost a month and how that compares with your usual groceries.

### What does "est." mean next to a price?
Manny estimated it. A price you enter, or one from a receipt, replaces it.

### What about things sold by the pound?
If the receipt shows the weight, Manny works out the price per pound. Packaged meat often shows only a total: choose **By the pound** and type the weight from the package. Everything else has a price each.

### Does a receipt count as spending?
No. Receipts only set prices for the list. Your spending still comes from the files you import, so nothing is counted twice.

### How do I get Manny on my phone?
It uses [Tailscale](https://tailscale.com), a free app that links your own devices privately. Go to **Settings → Phone**, turn it on and follow the steps. On the phone, open the address it shows, add it to your home screen, open it from there and type the pairing code.

### What can I do on the phone?
- **Dashboard:** safe to spend, what's left in your budgets, the last 30 days, bills coming up, goals and net worth. Tap a tile for more.
- **Shopping list:** check things off, add items, change prices and amounts, and scan receipts.
- **Goals:** add one, change it, or note money you put in or took out. Linking a goal to an account is done on the computer.
- **Subscriptions:** a calendar of what's coming up, this month and the next eleven, with or without your bills.
- **Ask Manny:** ask a question, answered on your computer.

Tap Manny's picture at the top to go back to the Dashboard.

The figures come from your computer and show when they were last updated.

### Does the phone work in a store with no signal?
Yes. It keeps its own copy of the list and figures. Changes and receipt photos wait on the phone, and sync when it can reach your computer with Manny open and the computer awake.

### What can the phone see?
The shopping list, item prices and scanned receipts, and summary figures: totals by day and category, budgets, upcoming bills and subscriptions, goals and net worth. It doesn't get your list of transactions. Anyone who can unlock the phone can see those figures. Unpair a phone any time in **Settings → Phone**; it erases the figures the next time it connects.

---

## Net worth and the future

### How is net worth worked out?
What you own (accounts you add, plus investments on the E*TRADE page) minus what you owe. Your credit card isn't listed as a debt, because its purchases and payments are already counted in your transactions.

### How do I add an account, a car or a loan?
**Accounts & net worth → What you own / What you owe**. Select anything to update its balance. A goal can be linked to an account so it updates itself.

### How do I enter my paycheck?
**Accounts & net worth → Your typical paycheck → Edit.** Enter a recent payday, your hourly rate and hours, your 401(k) and HSA, and your health, dental, vision and other deductions from a recent pay stub. The app assumes you're paid every two weeks. The app uses this for take-home pay, the forecast and the 50/30/20 check, and compares it against the paychecks it actually sees in your checking account.

> Tax estimates use federal brackets and **Montana** state brackets. If you live somewhere else, take-home pay and the forecast will be off by your state's difference. Your real deposits on the Transactions page are always exact.

### What is the forecast?
A year-by-year estimate of your cash, investments and retirement savings, based on your pay, your real spending and the growth rates you choose. Hover over the chart for details. Real results will differ, mostly because growth rates do.

### What do the sliders do?
They let you try "what if": a raise, more 401(k), spending less in a category, a different return. **What would help most** shows what spending 25% less in each category would add up to. Your real plan doesn't change unless you apply it.

### Can I plan for something big, like a house or a car?
Yes: add a **Life event**. It can be a one-time cost, a lasting monthly change, or both.

### Can it help with paying off debt?
**Paying off debt** compares the two common methods: smallest balance first, and highest interest first.

---

## Investments

### Does it connect to my brokerage?
No. There's no login and nothing is linked. You either type your holdings in, or drop in files.

### How do I bring in E*TRADE?
Drop files on the **Import** page:
- **PDF statements** from E*TRADE's documents area. Add as many as you have: the newest sets your holdings, and older ones fill in your past net worth.
- **Portfolio downloads** (CSV or Excel) set your current holdings, including cash-only accounts.
- **Transaction downloads** are recorded without counting as spending.

Other brokerages: type holdings in on the E*TRADE page with **Add holding**, using the ticker and number of shares.

### Where do prices come from?
Delayed public prices from Yahoo Finance. They refresh when you open the app and every 6 hours, or choose **Update prices**. Only the ticker symbols are sent, never your amounts.

### What about a high-yield savings account?
Add it under **High-yield savings and cash** with its balance and rate. Interest is estimated between updates, so correct the balance now and then.

---

## Ask Manny

### What is Ask Manny?
A chat page where you ask about your own money in plain words, such as "What changed in my spending compared with last month?" It looks up your records to answer and shows each lookup it made. It can also draft a budget, or make a Word, Excel, CSV or Markdown file, and saves it in your Library. It changes your records only when you ask it to (see below).

### Can Manny change things for me?
Yes, when you ask. Say "Move the Delta charge to Travel", "Set my dining budget to $250" or "Put $50 toward my trip goal". Each change shows as a card under the answer with an **Undo** button, and **Changes** under the message box lists them all. Transactions from a bank file keep their date, amount and account, and can be hidden but not deleted. Nothing can be changed in an answer that searched the web. It's a small model running on your computer, so check the card to see that it did what you meant.

### Can I see my list or budget while I talk to Manny?
Yes. Choose **Side panel** under the message box, or a link such as **View shopping list** under an answer. Your data opens on the right and the chat moves left. Rows Manny changes are marked "new", "was 2" or "removed" until your next message. You can check things off and change amounts there, select a row to edit it, or choose **Undo**. Drag the panel's left edge to resize it. In a small window the panel takes the chat's place; choose **Back to chat** to return.

### What does "Nothing was changed in this answer" mean?
Manny said it changed something, but nothing was saved. The app already asked it to try again. Ask once more in different words, or make the change yourself.

### Can I read my shopping list out loud?
Yes. In **Ask Manny**, choose the microphone, say something like "Make a shopping list: two gallons of milk, eggs, two pounds of chicken and bananas", then choose **Send**. Manny puts each item on the list, and it shows up on your phone too. You can also ask it to check off, remove or save lists.

### What do I need for it?
The free [Ollama](https://ollama.com) app, which runs the AI model on your own computer. Install it, then go to **Settings → Manny models** in Manny: it suggests models that fit your computer and downloads them. The models are large (about 2.5 GB to 30 GB), and bigger ones need more memory. The rest of Manny works without any of this.

### Does it send my finances anywhere?
No. The model runs on your computer, so your questions and records stay there. Only Ollama's model downloads use the internet.

### Can it search the web?
Yes, when you turn on **Web** under the message box. It turns off again each time the app opens. Manny searches DuckDuckGo, or Wikipedia when DuckDuckGo is busy, with no account or key. Each search shows as a step, and tags under the answer show which parts came from your records, the Library, the web, or the model's general knowledge. The search words go to DuckDuckGo or Wikipedia, and a page it reads is loaded from that site. Manny refuses searches that contain your own amounts, email addresses or account-style numbers, but it can't catch everything, so every search is shown to you.

### Can I talk to it instead of typing?
Yes. Choose the microphone at the left of the message box. The first time, Manny downloads a speech-to-text model (about 1.6 GB, or about 0.3 GB on a computer without a usable graphics chip). After that, your recording is turned into text on your computer, and nothing is sent until you choose **Send**.

---

## Your data and privacy

### Where is my data?
Only on your computer. Your records are never sent to a server, and Manny works without an account. What does leave your computer: stock ticker symbols, to look up prices; bug reports, if you choose to send them; and, if you use Ask Manny, its model downloads and, only while **Web** is on, the search words it writes. See [Ask Manny](#ask-manny). If you turn on phone access, your shopping list and summary figures go to your own phone over your private Tailscale network.

- **Mac:** `~/Library/Application Support/Budget/data.json` (in your user folder)
- **Windows:** `%APPDATA%\Budget\data.json` (paste `%APPDATA%\Budget` into File Explorer's address bar to open it)

### Is it backed up?
The app keeps one copy per day for the last 14 days, in a `backups` folder next to `data.json`. Your computer's own backups (Time Machine, or File History on Windows) include it too. You can also choose **Settings → Save a backup** to save a copy anywhere you like.

### How do I restore a backup?
**Settings → Restore a backup**, then pick a backup file. To use one of the automatic daily copies, go to the `backups` folder (see [Where is my data?](#where-is-my-data)).

### Can I move my data to another computer?
Yes, even between a Mac and a PC. Save a backup on the old computer, install Manny on the new one, and restore it there.

### Can I get my transactions out?
**Transactions → Export CSV** saves the transactions currently shown, with their categories, notes and tags. It opens in Numbers or Excel.

### How do I start over?
**Settings → Erase everything.** Save a backup first if you might want it.

---

## Updating and removing

### How do I update?
Download the newest installer for your computer from Releases and install it the same way.
- **Mac:** drag Manny into Applications again and choose **Replace**.
- **Windows:** run the new **Budget-Windows-Setup.exe**. It replaces the old version.

Your data lives separately, so it stays exactly as it was. The app doesn't update itself.

### Which version do I have?
- **Mac:** in Finder, select Manny in Applications and choose **File → Get Info**.
- **Windows:** **Settings → Apps → Installed apps**, then find Manny.

### How do I uninstall?
- **Mac:** drag Manny from Applications to the Trash. To remove your data too, delete the folder `~/Library/Application Support/Budget`.
- **Windows:** **Settings → Apps → Installed apps → Manny → Uninstall**. To remove your data too, delete the folder `%APPDATA%\Budget`.

## When something looks wrong

### My income is missing or my spending looks doubled.
Income only appears once you import the account your paychecks go into, usually checking. If spending looks doubled, a card payment may be categorized as spending: find it and set it to **Transfers & Card Payments**.

### Charges show up as income, or income as charges.
The file used the opposite sign from what the app expected. Remove that import (**Import → Past imports → Remove**) and import it again, and check the preview before confirming.

### A PDF won't import.
Only PDFs with real text work; a scanned image of a statement can't be read. Try the CSV download from the same bank instead.

### It says "Your saved data could not be read, so saving is paused."
The app stopped saving to protect your data. Go to **Settings → Restore a backup** and pick the most recent daily copy from the `backups` folder.

### How do I report a bug?
1. Choose **Report a bug** at the bottom of the sidebar, on the page where it happened.
2. Say what you did and what went wrong, and what you expected instead. If the app noticed an error message, you can include it.
3. Choose **Send report**, or **Save report** if Manny isn't connected yet. Saved reports are kept on your computer until you send them.

To send reports straight from Manny, connect the Compass Software account you downloaded it with. In **Settings → Bug reports**, choose **Get a code**, sign in on the page that opens, then type the code in Manny. New reports are then sent as you save them, and the answer shows up under the report. Reports you wrote before that stay on your computer until you choose to send them. The connection can only send bug reports, and **Disconnect** ends it.

Without an account, go to **Settings → Bug reports** and choose **Email reports**. The app saves a file of your reports and opens your mail app with an email ready to send. Attach the file you just saved, then send it.

**Download file** saves the reports without emailing them, if you'd rather send them another way. If no mail app opens, email that file to the address shown in Settings.

A report only holds what you wrote, the page, the app version, your computer's system and any error messages or phone activity you chose to include. Never your transactions, amounts or accounts.

### Something else?
Use **Report a bug**, or open an issue on this repository and describe what you saw. Please don't attach your real bank files or screenshots with account numbers.
