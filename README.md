# Bank CSV checker

A small browser tool that checks a bank or broker statement CSV before you import it into a budgeting app.

**Try it:** https://benjibeeptan.github.io/bank-csv-checker/

## Why

[Actual Budget issue #9415](https://github.com/actualbudget/actual/issues/9415): importing a broker CSV crashed the app. Its amount parser only treats `.` or `,` as a decimal point when 1–2 or 4–9 digits follow, so amounts with 12–16 decimals (and values like `-1.26313799999993E-06`) lost their decimal point. `-18.818689242668` became `-18,818,689,242,668`.

## What it does

- Reads every amount exactly, as text, never as a floating-point number
- Handles `$`, brackets, DR/CR, trailing minus, European `1.234,56`, scientific notation
- Flags rows that lose precision or have unclear separators; anything unreadable is an error, never $0
- Shows what Actual Budget's current parser would import, row by row
- Copies a cleaned CSV that imports safely into any budgeting app

Everything runs in your browser. Files are never uploaded.

Tested with 25,000 generated amounts and CSV edge cases.

Built by Benjamin Tan with an AI coding assistant, December 2026.
