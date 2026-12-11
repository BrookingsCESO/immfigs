# immfigs

Interactive figures for the deportation briefs. Each page is self-contained: the data is written into the file, and it uses no outside scripts (Inter font from Google Fonts, falling back to Helvetica/Arial).

| File | Figure |
|---|---|
| `fig3_removals_returns_toggle.html` | Piece B Figure 3: border and interior removals and returns (tabs) |
| `fig9_third_country_sankey_interactive.html` | Piece B Figure 9: third-country removals (Sankey; hover for counts) |
| `fig_source_timeline_interactive.html` | Piece A: data source timeline (add `?static` to the address to skip the animation) |

Embed with an iframe, e.g.

```html
<iframe src="URL-OF-PAGE" width="100%" height="700" style="border:0;" title="Figure 3"></iframe>
```

Source: `updated/figures/interactive/` in the ICE-Enforcement-Project repo. If a page is rebuilt there, copy it here.
