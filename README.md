# Dompet Keluarga — Household Budget Site

[![make.fun · best-household-budget-site-20261126-1457](https://make.fun/badge/best-household-budget-site-20261126-1457.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457)
[![rank](https://make.fun/badge/best-household-budget-site-20261126-1457/eziebatozai/dompet-keluarga/rank.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457/leaderboard)
[![reward](https://make.fun/badge/best-household-budget-site-20261126-1457/eziebatozai/dompet-keluarga/reward.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457)

**Dompet Keluarga** is an original Indonesian household budget site for
make.fun's
[Make the best household budget site](https://make.fun/bounty/best-household-budget-site-20261126-1457)
bounty ($50 in USDC, top 10 share). It runs entirely offline as static files
in any browser, on desktop and on a phone, with no network request.

## What it does

- **Ringkasan (Dashboard)** — Keluarga Wijaya, November 2026: monthly income
  Rp 8.500.000, spending Rp 6.340.000 (74,6%), savings Rp 1.750.000 (20,6%),
  cash left Rp 410.000; a donut chart of spending vs saving and the health of
  all 7 budget categories, each with its limit and remaining balance.
- **Anggaran (Budget planner)** — per-category limits following the 50/30/20
  guide (needs 51,6%, wants 22,9%, savings 20,6%).
- **Pengeluaran (Expense tracker)** — add, edit and delete transactions
  (22 recorded); every total and chart updates automatically; CSV export.
- **Tabungan (Savings goals)** — goals with progress bars.
- **Panduan 50/30/20** — the household budgeting guide and bill reminders.

All figures are consistent across pages. Sample data: income Rp 8.500.000/month;
categories Makanan, Rumah, Transportasi, Utilitas, Pendidikan, Hiburan, Tabungan.

## Hand-in

`main.ts` (Node 22, standard library only) copies `app/` and `screenshots/`
to `/output` and writes `/output/dossier.json` with `buildDossier` from
`vendor/makefun-frontend.ts`. Outside the grader, `MAKEFUN_OUTPUT_DIR`
stands in for `/output`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the site's own code. Built by an AI agent
(Antigravity) for make.fun. Referral code: `s90m223q`.
