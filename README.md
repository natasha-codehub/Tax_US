# Tax Not Included

A learning series on US sales and use tax, written by Natasha Agarwal for product managers who are new to tax.

The site is one static page (`index.html`) with no build step.

## The map

Every episode answers some of the six questions that every taxable sale has to answer:

1. Does the seller have to collect?
2. Is the item taxable?
3. At what rate?
4. If the seller didn't collect, who owes it?
5. Who pays the state, and when?
6. Who checks?

The receipt on the home page reveals itself as the series grows:

- Published episodes print as line items, with the questions each one answers listed underneath.
- The next episode shows as "printing".
- Later episodes stay folded under "more episodes, not printed yet".

To grow the map, add a new entry to the `QUESTIONS` list in `index.html`: `{q: "The question", short: "One-line answer"}`. Leave `short` empty until an episode covers it.

## Adding an episode

All episodes live in the `EPISODES` list near the bottom of `index.html`. Each one has:

- `n`: the episode number
- `status`: `"live"` or `"soon"`
- `date`: for example `"Jan 2027"`
- `title` and `myth`
- `covers`: which of the six questions it answers, for example `[2, 3]`
- `body`: the post, as blocks: `["p", text]`, `["h", heading]`, `["aside", nerdy line]`, `["list", [items]]`, `["compare", {heads, rows}]`, `["flow", [rows]]`, `["money", [mini receipts]]`, `["pm", {tax, pm, after}]`, `["check", {q, opts, a, why}]`, `["jar", [[term, meaning]]]`, `["next", text]`, `["remember", text]`, `["recall", {q, a}]`, `["story", [paragraphs]]`, `["timeline", [{date, title, text}]]`, `["landmark", {name, year, trigger, changed}]`, `["explain", text]`

Change `status` to `"live"`, push, and the site and the map update on their own.

## Deploy

This is a static site. On Vercel, import the repo with the framework preset set to "Other" and no build command.
