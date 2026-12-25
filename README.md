# Empty trip analysis

<p>
<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/hero-tall-dark.svg"><source media="(max-width: 600px)" srcset="docs/img/hero-tall-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/img/hero-wide-dark.svg"><img src="docs/img/hero-wide-light.svg" width="100%" alt="A map of Europe drawn from the GPS tracks of three simulated trucks over six weeks, with the stretches driven empty marked."></picture>
</p>

How many trips does a truck fleet run empty, and what would cutting them really save? This repo answers that in SQL, from raw GPS positions and load/unload events. The fleet is simulated: 120 trucks in Europe over a year.

## The answer

- **17,321 empty trips a year**, 23.0% of all kilometres, at a cost of **EUR 4.73M**.
- Cutting them by 30% saves EUR 1.42M, or **EUR 885k** once detours and the cost of the programme are paid.
- 80% of the empty kilometres come from runs of 300 km or more. Short hops are almost half of the trips and only 2% of the distance, so the savings are in return loads for the long runs.

![The Streamlit page: key figures, sliders for the savings scenario, empty share by month and a map of long empty runs](docs/app.png)

## How it works

Nothing in the data says "empty". Each truck's track is cut at every load and unload, and a stretch that starts with an unload is empty.

The simulator keeps the right answers in a separate table that only the tests can read. All 37,492 stretches were labelled correctly, and the total distance is within 0.004%.

The money rests on assumptions, not measurements. They are all in [one file](dbt/seeds/cost_assumptions.csv), and you can change them on the page.

## Run it

You need Docker and [uv](https://docs.astral.sh/uv/).

```bash
cp .env.example .env              # set a password
docker compose up -d --wait       # PostgreSQL 17
uv sync --all-groups
set -a; . ./.env; set +a

uv run empty-trips generate       # about a minute
uv run dbt build
uv run empty-trips report         # the numbers above
uv run streamlit run app/app.py   # the page in the screenshot
```

## Read more

- [Why the data is synthetic](docs/details.md#why-synthetic-data), and how it compares with the real EU average
- [The simulator, the detection and the cost model](docs/details.md#how-it-works)
- [What the tests check](docs/details.md#tests)

MIT licensed.
