# Contributing

Thanks for helping keep this list useful. Every workshop lives in one list, `W`, near the bottom of [`index.html`](index.html), one workshop per line. You do not need to change anything else on the page.

## Add a workshop

1. Open [`index.html`](index.html) and click the pencil icon. GitHub will fork the repo for you.
2. Find the line `const W=[` and copy an existing line in that list. Keep the comma at the end of each line and none after the last one.
3. Edit the six values (see [Fields](#fields)).
4. Open a pull request with a link to the page where you found the details (the workshop website or its OpenReview page).

Example line:

```js
["FLoRes","Efficient NLP for Low-Resource Languages","https://flores-workshop.github.io/","2027-01-19","2027-02-17","B"],
```

## Fields

Each line has six values, in this order:

| # | What to put | Example |
|---|---|---|
| 1 | Abbreviation, or `""` if the workshop has none | `"FLoRes"` |
| 2 | Full workshop name | `"Efficient NLP for Low-Resource Languages"` |
| 3 | Workshop website (`https://`). If there is none, use its OpenReview page | `"https://flores-workshop.github.io/"` |
| 4 | Direct paper submission deadline as `YYYY-MM-DD` (AoE), or `""` if not announced | `"2027-01-19"` |
| 5 | ARR commitment deadline as `YYYY-MM-DD` (AoE), or `""` if none | `"2027-02-17"` |
| 6 | Paper type: `"A"` archival only, `"N"` non-archival only, `"B"` both, or `""` if not stated | `"B"` |

The page groups workshops by deadline, sorts them by abbreviation, and counts the days left on its own. A workshop with `""` as its deadline shows as **TBA**.

## Fix or update a workshop

Edit its line and say why in the pull request (for example, "deadline extended to Jan 26 per the workshop website").

Use the direct submission deadline in field 4 and the ARR commitment deadline in field 5. If a workshop has an abstract deadline or extra tracks with different dates, mention them in the pull request.

## Remove a workshop

Delete its line and say why in the pull request (for example, "workshop withdrawn from COLING 2027").

## Check locally (optional)

Open `index.html` in a browser. If the list does not appear, check for a missing comma or quote in the line you changed.

## Source

The list starts from the [COLING 2027 workshops on OpenReview](https://openreview.net/group?id=coling-iccl.org/COLING/2027/Workshop), with deadlines checked against each workshop's website.
