# Centitell

**Planning the start to a better future.**

Centitell is a personal budgeting web app that runs entirely in your browser. Track income and expenses month by month, set savings goals, automate recurring bills, and see where your money goes, with no account, server, or sign-up.

**Live demo:** https://rikato-hub.github.io/Centitell/ 

<img width="1917" height="862" alt="Screenshot 2026-11-08 122024" src="https://github.com/user-attachments/assets/df4fb20f-0724-4079-9e0f-351e5661f7fa" />
Screenshot of Trend Chart Without sample data:
<img width="1917" height="862" alt="Screenshot 2026-11-08 122620" src="https://github.com/user-attachments/assets/d6ac764d-261c-4104-91b0-ae9f7180e0a8" />
Screenshot of Trend Chart With sample data:
<img width="1917" height="863" alt="Screenshot 2026-11-08 122905" src="https://github.com/user-attachments/assets/a948093c-487f-435c-8215-b12c29735a8f" />


## Features

- **Monthly budgeting:** step through months with the ‹ › arrows. Each month shows income, spending, and what's left.
- **Income and expense tracking:** add, review, and delete transactions with categories, dates, and notes.
- **Spending reports:** a category breakdown for the month and a six-month trend chart. The chart has a labeled time axis and money axis, value labels, tooltips, and an average-spending line.
- **Savings goals:** set a target, add contributions, and watch the progress bar fill.
- **Recurring transactions:** save paychecks, rent, subscriptions, and other repeating items, then post them to any month in one click. Items already posted are never duplicated.
- **Local profiles:** several people can share one device. Each profile has its own name, PIN, and separate data. New profiles can start empty or as a copy of an existing one. Profiles can be renamed or deleted by retyping the PIN.
- **Backup and restore:** export a profile as JSON (full backup) or CSV (transactions), and import a JSON backup.
- **Sample data:** one button fills a profile with six months of realistic example data, so you can explore the app immediately.
- **Personalization:** four color themes, an invert-colors option, a choice of fonts, and currency selection.
- **Responsive design:** works on phone and desktop, with smooth transitions and support for reduced-motion preferences.

## Getting started

### Use it online
Open the live demo link above. Choose **Start**, create a profile, and begin adding transactions. To explore with example data, open the **Backup** page (top right) and choose **Load sample data**.

### Run it locally
No build step or dependencies are needed.

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

### Host it yourself (GitHub Pages)
1. Push `index.html` to a repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. Your site will be available at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Your data and privacy

- All data is stored in your browser's local storage, on your device only. Nothing is sent to a server.
- Data is tied to the browser and web address you use. Clearing browser data or switching devices means starting fresh, so **export a JSON backup regularly**.
- To move data to another device or address, export a JSON backup and import it there.
- **Profile PINs are a convenience lock, not strong security.** Profile data is stored unencrypted in the browser, so someone with technical skill and access to your device could read it. If you forget a PIN, that profile cannot be opened, so keep a backup.

## Tech

- HTML, CSS, and vanilla JavaScript in a single file, with no frameworks and no build tooling
- Charts drawn with inline SVG, with no charting libraries
- Browser `localStorage` for persistence
- Web Crypto (SHA-256, salted) for hashing profile PINs
- Google Fonts, with system fonts as fallbacks

## Project structure

```
index.html   # the entire app: markup, styles, and logic
README.md 
```

## Limitations and ideas for the future

- No bank connection. Importing transactions from a bank's CSV export is a planned improvement.
- Cloud sync and real user accounts would need a backend.
- Per-category budget limits with warnings, editable transactions, and custom categories.
- Installable app support (web manifest and offline caching).

## Acknowledgments

Built with the assistance of Claude, an AI assistant from Anthropic.
Built with the assistance of ChatGPT.

## License

License used is a MIT License 
