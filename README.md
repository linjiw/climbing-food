# Climbing Food 食物总清单

A clean, mobile-friendly static web page that displays a food shopping list
(火锅采购 + Costco 小票 + Amazon Grocery), hosted on GitHub Pages.

## Live site

Once GitHub Pages finishes building: **https://linjiw.github.io/climbing-food/**

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | The static, read-only food list page (search + filter + summary stats) |
| `food-data.json` | The data the page reads — edit this to update the list |
| `*.jpg` | Source receipt / cart photos shown on the source cards |

## How it works

`index.html` fetches `food-data.json` at load time (a plain relative fetch, so it
works on any static host) and renders categories, source cards, and summary stats.
There is no backend — it's intentionally read-only and trimmed down to just
showing the list.

## Updating the list

Edit `food-data.json` (add items to the `items` array, following the existing
shape) and commit. GitHub Pages redeploys automatically.

## Local preview

Because the page uses `fetch`, open it through a local server rather than
`file://`:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```
