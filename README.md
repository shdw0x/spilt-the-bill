# Spilt the Bill

A bill splitter that never loses a paisa. Enter a total, a headcount and an optional tip — it hands every person a share, and the shares add back up to **exactly** the original amount, down to the last cent.

**[Live demo → projects.shdw0x.com/spilt-the-bill](https://projects.shdw0x.com/spilt-the-bill/)**

No frameworks. No build step. No network calls. Three files and a text editor.

---

## The problem it actually solves

Dividing `₹1,000` between three people on a calculator gives `333.333…`. Round each share to two decimals and you've quietly lost a paisa — multiply that across a table of eight and someone is always short by the end of the night.

This app works in **integer cents**, not floats:

```
totalCents    = round(total * 100)      // 100000
baseCents     = floor(totalCents / n)   // 33333
remainder     = totalCents % n          // 1
shares        = base, base, …, base+1   // first `remainder` people pay one cent more
```

`sum(shares) === totalCents` is asserted after every calculation, and the result panel tells you whether the split balanced. The odd paisa is *allocated*, never dropped.

## Features

- **Exact penny balancing** — remainder cents distributed over the first *n* shares; the total always reconciles.
- **Live calculation** — updates as you type, no button required.
- **Tips** — 0 / 10 / 15 / 20 %, added before the split so the tip is divided too.
- **8 currencies** — USD, EUR, GBP, INR, JPY, CAD, AUD, CHF.
- **Named people** — rename each share ("Aman", "Priya", …) instead of "Person 1". Names flow into the summary and exports.
- **Occasion label** — tag a split as Dinner, Road Trip, Groceries…
- **Copy summary** — plain-text breakdown to the clipboard, with a `execCommand` fallback for non-secure contexts.
- **Export `.txt`** — the same summary downloaded via a `Blob`; nothing leaves the device.
- **Saved history** — every logged split persists to `localStorage`, with reload, delete-one, clear-all and a live count badge.
- **Draft autosave** — close the tab mid-entry and your inputs are still there on return.
- **Real validation** — empty, zero, negative, non-numeric and absurdly large values are rejected with a visible alert, `aria-invalid`, and focus moved to the offending field.
- **Keyboard & screen-reader friendly** — labelled controls, `aria-live` alert region, toast announcements, visible focus states.

## Running it

```bash
git clone https://github.com/shdw0x/spilt-the-bill.git
cd spilt-the-bill
open index.html          # or: python3 -m http.server 8000
```

Opening the file directly works; only clipboard writes behave better over `http://localhost` or HTTPS.

## Structure

```
index.html    366 lines   markup, form, result & history panels
style.css   1,413 lines   the kinetic-orange brutalist design system
script.js     846 lines   split algorithm, rendering, storage, export
```

No `package.json`, no dependencies, no analytics, no tracking. All state lives in your browser.

## Origin

Built at **IIT's zero-code hackathon** from the problem statement *"split the bill"* — three prompts, zero hand-written scaffolding, then hardened well past the demo. The repository is named `spilt-the-bill` after the original typo, which is why the URL reads that way.

## License

[MIT](LICENSE) © 2026 Naveed Shaikh
