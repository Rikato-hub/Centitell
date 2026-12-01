# Centitell

Centitell is a single-file personal budgeting app. Choose a month to see what came in, where it went, and how much is left. A six-month chart shows how that month compares with the five before it.

## Quick start

Download the HTML file and open it in your browser. The app runs directly from the file and has no build step. [Centitell.html](./Centitell.html)

- **Try the sample.** Select **Explore a sample**, then **+ Add expense**. Enter `25`, choose **Food**, keep the displayed date, and select **Add transaction**. Return to **Overview** to see **Spent** rise by $25 and **Left this month** fall by $25. Sample edits last for the session.
- **Start your own budget.** Choose **Open my budget** on the welcome screen or in the sample’s **Settings**. Select **+ New profile**, enter a name and a PIN of 4 to 8 digits, then select **Create profile**.

## What you can do

| Area | Features |
| --- | --- |
| Overview | Browse months, see spending by category, and compare income, expenses, and average spending on the trend chart. |
| Transactions | Record dated income and expenses with an optional note. Under **Show recurring transactions**, set up paychecks or bills, then choose **Post all** for the selected month. Centitell skips items already posted for that month. |
| Goals | Set a savings target, add contributions, and see the amount saved and percentage complete. Contributions update the goal independently of the monthly balance. |
| Settings | Switch profiles, choose a theme and typeface, invert colors, or select one of 12 display currencies. Changing the currency preserves the numeric amounts entered. |

## Responsive layout

Income and Spent sit side by side on one continuous background. On a laptop, transaction and goal forms share the width of the tab with their respective lists. On a phone, the forms stack above the lists and the chart resizes to fit. The interface respects the device’s reduced-motion setting.

## Storage and backups

Each profile saves its budget in the current browser’s `localStorage`. The PIN controls access through the interface. Budget records and exported files are readable as plain text.

- **To move or restore a budget**, choose **Backup → Export JSON (full backup)**. Open the destination profile, select **Backup → Import JSON**, and confirm. Importing replaces that profile’s transactions, recurring items, goals, and settings.
- **To use a spreadsheet**, choose **Backup → Export CSV (transactions)**. The CSV includes the date, type, category, amount, and note for transactions across all months.

## Development

The HTML, CSS, and vanilla JavaScript are in `Centitell.html`. CSS Grid and Flexbox handle the layout. A `ResizeObserver` redraws the SVG trend chart when its available width changes.

For local development with Python 3, run this command from the folder containing `Centitell.html`.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Then open [Centitell on the local server](http://127.0.0.1:8000/Centitell.html).
