# Mortgage Calculator & Amortization Schedule

A single-file mortgage calculator with a fully interactive amortization schedule. No build step, no frameworks, no external dependencies — just open the HTML file in any browser.

**▶ Live demo: https://sydsbike.github.io/mortgage-calculator/**

## Features

- **Loan setup** — enter loan amount, APR, term (years), and start date; the standard monthly payment is calculated instantly.
- **Full amortization schedule** — every payment broken down into principal, interest, and remaining balance, with due dates.
- **Interactive extra payments** — each row has an editable "Extra payment" field. Type a value and the entire schedule below recalculates in real time (balances, principal/interest split, and payoff date). Editing focus is preserved while you type.
- **Early payoff** — if extra payments clear the loan early, the table truncates at the zero-balance row and highlights it.
- **Summary panel** — monthly payment, payoff date, total interest, and total paid, plus a *with-vs-without* comparison (interest saved and time saved) whenever extra payments are entered.
- **Convenience tools** — apply a fixed extra to every month, or clear all extra payments at once.

## Usage

Visit the [live demo](https://sydsbike.github.io/mortgage-calculator/), or open [`index.html`](index.html) in a web browser. That's it.

## Technical notes

- Pure HTML/CSS/JavaScript in one file; all calculations run client-side.
- Standard amortization formula: `M = P · r(1+r)ⁿ / [(1+r)ⁿ − 1]`, where `r` = monthly rate (APR/12) and `n` = total number of payments. The 0% interest case is handled separately.
- Currency is rounded to two decimals throughout; the final payment is adjusted so the balance lands on exactly zero.
- Extra payments are capped per row so the balance can never go below zero.
- The first payment is due one month after the start date (standard mortgage convention).
