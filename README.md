[README.md](https://github.com/user-attachments/files/35577018/README.md)
# Highland Leaf Tea: a 5-question dashboard

An interactive, animated HTML dashboard for Highland Leaf Tea PLC (12 estates in Sri Lanka, 2021 to 2025). It answers five CEO questions in plain pictures. No build step, no libraries: open `index.html` in a browser.

## Pages

| Page | What it shows |
|---|---|
| **Home** | Full-screen tea plantation hero with drifting mist, falling leaves, a custom logo, a short intro to Highland Leaf Tea, and three rotating slides |
| **Overview** | Year picker (2021 to 2025), four KPI cards with change vs the previous year and mini trend lines, a replayable five-year story, and quick links to the five questions |
| **1. Record?** | Was 2022 really a record year? Rupees +33%, dollars −20%, volume −24% |
| **2. Output** | What hit production? Fertiliser −89% from May 2021, output about 64% of normal six months later |
| **3. Price** | Where do we earn most per kilo? Low-grown $4.42, high-grown Jul to Sep premium +8.7% |
| **4. Targets** | Are estates hitting targets? 75.7% in 2022, 99.5% in 2025, filterable by elevation |
| **5. Buyers** | Who buys our tea? Top 3 markets about 58%, filterable by year |

## Interactive features

- **KPI cards:** change vs last year, with a mini trend line and a hover tooltip of all five years.
- **Filters:** year (Overview, Buyers), elevation (Targets), and line toggles (Records, Output).
- **Tooltips:** every bar, column, line point, heatmap cell and KPI card.
- **Animations:** count-up numbers, lines that draw, bars that grow, parallax and Ken Burns on the home hero, and a story that plays itself.
- **Layout:** fills the browser window on desktop; stacks and scrolls on phones. Animations stop for visitors who ask for reduced motion.

## Files

```
index.html          the whole dashboard (HTML, CSS, JavaScript)
plantation-1.jpg    background and hero image
plantation-2.jpg    second hero image (lower resolution, softened on purpose)
logo.svg            the Highland Leaf logo, also used as the browser tab icon
IMAGES.md           what each image and graphic does
README.md
```

Keep the images and `logo.svg` in the same folder as `index.html`. See `IMAGES.md` for what each one does.

## Run it

Download or clone the repository and double-click `index.html`.

## Publish with GitHub Pages

1. Create a repository and upload all the files.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
3. Your site appears at `https://<username>.github.io/<repository>/` after about a minute. Link to a page directly with `#q3`, `#ov` and so on.

## Where the numbers come from

Calculated from the Highland Leaf star-schema CSVs and checked against `Validation_Checks.csv`: revenue USD 2025 $15.68M, 2022 change LKR +32.7% / USD −20.1% / volume −23.6%, 2022 target attainment 75.7%, top 3 markets 58.4%.

- **Revenue:** sold lots only, converted to US dollars at each month's rate.
- **Output index:** monthly made tea against the January to October 2021 average; fertiliser against January to April 2021. The Power BI model uses a seasonal "normal", so single months can differ slightly.
- **Estate heatmap:** attainment rounded to whole percentages.
- **Rainfall:** November to May averaged about 198 mm in the slump winter and 203 to 209 mm in other years, so weather does not explain the drop.
- **Jul to Sep premium (+8.7%), 24.6% volume share and the $62k estimate** come from the DAX model.

## Limits

The data is embedded, so this is a snapshot and not a live report. The scenario planner lives in the Power BI version only.
