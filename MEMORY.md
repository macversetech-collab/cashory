# Cashory — project memory (shared by all AI agents)

Read at the start of every task. Update it at the end (see AGENTS.md → Project Memory). Last updated: 2026-12-02.

## This app
- Personal money tracker for the owner only.
  - Money in and out by category (Showline, Birthday Cake, Fund …).
  - Each category lives in one account (KBZ, AYA, KPay, AYA Pay, Cash).
- Offline on the phone, syncs through Supabase. Sign-ups are off (owner only).

## Owner notes (from Claude memory export 2026-11-17)
- app is named Cashory; locked the current theme; deploying it with a new, separate Supabase project, Vercel hosting (GitHub → Vercel, like Proflo) and email + password login
- Cashory is live at cashory-psi.vercel.app, and they added the custom domain cashory.ashbakery.com (Cloudflare DNS); code in its own private GitHub repo, macversetech-collab/cashory
- planning a personal (not shop) money in/out tracker, easy to manage on iPhone
- going app-first; a Telegram bot and AI layer come later
- wants entries filed under categories, per-category +/- totals, per-bank totals on Home, and summaries by month, in/out, category, title, and all-time to date
- currently keeps these accounts in Apple Numbers (a sheet per category with Date/Deposit/Withdraw/Remark) and finds fixing it by hand tedious; wants monthly summaries from the app
- categories they use: Showline, Birthday Cake, Profits, Fund, Dad&Mom, For Me, Own Account, Jar Gyi; each category sits under one account, set and editable in Settings (also for new categories)
- default accounts Bank, KPay, AYA Pay, Cash, with more addable in Settings; Home's big card shows each account's total rather than one grand total
- entries are mostly note + amount + category; wants suggestions for notes they usually type; checks how much is left per category, which note each +/- was, this month's summary and all-time summary
- app theme: going with a cool light theme exactly like Proflo (Proflo) (tried light green + yellow, then dark blue gradient — neither felt right); keeps status colours colourful; bank/account icons shown as circles; doesn't like black
- wants it to look/feel like Proflo (Proflo): floating icon-only tab bar, −/+ pills on Home (no glow, modern colours — big red/green didn't fit the UI), clean fonts; Settings grouped into sections you tap into, with app info
- Home should hide accounts with no balance; likes choosing a colour per category
- wants Entries as a monthly statement per category (and per account): opening balance, what came in, what went out, closing balance; opens on this month — only looks month by month
- main cards: calm, muted green→teal from the app icon (not bright); bank tags in brand colours so KBZ and AYA stand apart (KBZ blue, AYA red)
- keeps the app project in "Downloads/application TEST/Cashory" on their Mac, next to their "💵 Bank Statement.numbers" file; wanted their Numbers data loaded into the app, and plans to deploy it next

## Pending
- (none recorded yet)
