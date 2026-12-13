# Cat Trip Planner — Montreal → Wellington, Feb 2027

A single-page planner for bringing two cats from Montreal to Wellington in
February 2027: compare itinerary options (leave before vs after Waitangi Day),
then work through a checklist covering annual leave, flights, MPI import
permit, Auckland quarantine, pet transporter and paperwork — with
booked/confirmed ticks, prices, dates, confirmation references and notes for
each item, plus a budget summary.

Everything is in one self-contained `index.html` (inline CSS + JS, no external
dependencies), so it works offline and on GitHub Pages.

## Use it on GitHub Pages

1. Push `index.html` (and this README) to the repository's `main` branch.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select
   branch **`main`** and folder **`/ (root)`**, then save.
4. After a minute or so, the site is live at
   `https://<username>.github.io/<repo-name>/`.

Note: GitHub Pages on a private repository requires a paid GitHub plan
(Pro/Team/Enterprise). On a free plan the repository must be public for Pages
to serve it — the page itself contains no personal data beyond trip
dates/prices, but decide accordingly.

## Use it locally

Just open `index.html` in any browser (double-click it, or
`open index.html`). No server or build step needed.

## Your data

Entries (ticks, prices, notes, chosen option) are stored only in your
browser's **localStorage** under the key `catTripPlanner.v1` — nothing is sent
anywhere. That means:

- Entries are per-browser/per-device; they don't sync between phone and laptop.
- Clearing browser site data erases them.
- Use **Export entries (JSON)** in the page to back them up or move them to
  another device, and **Import entries** to restore.

## Prices

Flight estimates were checked on 12 Dec 2026 (economy, 1 adult) and will
change. The 30% Air Canada promo estimate assumes the discount applies to the
base fare only. Cat cargo, quarantine, vet/CFIA and transporter fees are not
included in the flight estimates — enter actuals in the checklist as you book.
