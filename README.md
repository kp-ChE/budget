# Manny

A private budgeting app for Mac and Windows. Import files from your bank and cards, and Manny sorts your spending, keeps a monthly budget, finds your subscriptions and estimates your net worth. It's free, needs no account, and stores your finances on your computer.

## Download

| Your computer | Download the newest version |
|---|---|
| Mac with Apple silicon (M1 or newer) | **[Budget-Mac-AppleSilicon.dmg](https://github.com/kp-ChE/budget/releases/latest/download/Budget-Mac-AppleSilicon.dmg)** |
| Mac with an Intel processor | **[Budget-Mac-Intel.dmg](https://github.com/kp-ChE/budget/releases/latest/download/Budget-Mac-Intel.dmg)** |
| Windows 10 or 11 | **[Budget-Windows-Setup.exe](https://github.com/kp-ChE/budget/releases/latest/download/Budget-Windows-Setup.exe)** |

Not sure which Mac you have? Choose **Apple menu → About This Mac**: a **Chip** like "Apple M2" means Apple silicon, a **Processor** like "Intel Core i5" means Intel. Macs need macOS 12 or newer. Every version is on the [Releases](https://github.com/kp-ChE/budget/releases) page.

## Install

**Mac**
1. Open the .dmg and drag **Manny** onto **Applications**, then open it from Applications.
2. The first time, macOS says it can't verify the app. That's expected, because Manny isn't sold through Apple. You only do this once:
   - **macOS 15 or newer:** choose **Done**, open **System Settings → Privacy & Security**, scroll down and choose **Open Anyway**.
   - **macOS 12 to 14:** Control-click Manny in Applications, choose **Open**, then **Open** again.

**Windows**
1. Open **Budget-Windows-Setup.exe**.
2. If you see **"Windows protected your PC"**, choose **More info**, then **Run anyway**. That's expected, because Manny isn't sold through Microsoft.
3. Manny installs itself, adds shortcuts to the Start menu and desktop, and opens.

## Help

**[Questions and answers](FAQ.md)** covers installing, importing, budgets, subscriptions, net worth, investments, backups and fixing odd-looking numbers.

## Your data

Everything is stored only on your computer, with a daily backup kept for 14 days. On a Mac that's `~/Library/Application Support/Budget`; on Windows it's `%APPDATA%\Budget`. Your records never leave it, except that a phone you pair gets your shopping list and summary figures over your own private Tailscale network. Stock ticker symbols are sent to look up prices, and bug reports are sent if you choose to. If you use **Ask Manny** (optional, with the free [Ollama](https://ollama.com) app), its models are downloaded, and the search words it writes go to DuckDuckGo or Wikipedia, but only while you have **Web** turned on.

Manny was previously named Budget. Installer file names and the data folder retain their original names so existing downloads and saved finances continue to work.
