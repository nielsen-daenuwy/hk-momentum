# Start here

For someone new to this project.

This is a free website that ranks Hong Kong Main Board stocks for 2 to 7 day swing trades, using end-of-day data.

- Live site: https://nielsen-daenuwy.github.io/hk-momentum/
- Code: https://github.com/nielsen-daenuwy/hk-momentum

## How it works in one line

GitHub runs the Python code in `scanner/` on weekdays → it writes `site/data/latest.json` → the web page in `site/` displays that file.

There is no server and no database.

## Which files to focus on

Read these four, in this order:

| # | File | What it is |
|---|---|---|
| 1 | [`README.md`](README.md) | What the screener does: filters, factors, setups, trade plan |
| 2 | [`scanner/config.py`](scanner/config.py) | Every setting in one place. Start here to change behaviour |
| 3 | [`scanner/engine.py`](scanner/engine.py) | The model: factors, scores, setups, entry, stop, target. **The most important code** |
| 4 | [`scanner/run.py`](scanner/run.py) | Runs the whole scan from start to finish |

Then open the others only when your task needs them.

| If you want to change | Open |
|---|---|
| A threshold, weight or number of picks | `scanner/config.py` |
| A factor, setup rule, stop or target | `scanner/engine.py` |
| Which stocks are included, market cap, sector | `scanner/universe.py` |
| Price downloads or the Hang Seng Index data | `scanner/prices.py` |
| Holidays and "is the data out of date" | `scanner/market_calendar.py` |
| Results-date warnings | `scanner/events.py` and `events.csv` |
| What the page shows and how it behaves | `site/app.js` |
| Page text and sections | `site/index.html` |
| Colours, layout, mobile view | `site/style.css` |
| When the scan runs, how it is published | `.github/workflows/scan.yml` |
| Automated checks | `tests/test_engine.py` |

**Do not edit by hand:** `site/data/` and `cache/`. The scan writes them.

## Things that will catch you out

1. **Pushing to `main` changes the live site** within a few minutes. For anything bigger than a small fix, work on a branch and ask for a review.
2. **Pull before you start and again before you push.** The scan commits new data to the repository by itself.
3. **Tests do not run on branches or pull requests.** Run them yourself. They run on GitHub only for `main`.
4. **Some logic exists twice**, in Python and in JavaScript. Change both:

   | Logic | Python | JavaScript (`site/app.js`) |
   |---|---|---|
   | Score formula | `engine.score` | `score` |
   | Expected latest session | `market_calendar.expected_session` | `freshness` |
   | Wide-stop and "buy above" rules | `engine.plan` | `wideStop`, `breakAbove` |

5. **A new field in the JSON needs the page to cope without it**, because the published file may be older than the code.
6. **The repository is public.** Never add passwords, API keys or personal files.

## Run it on your computer

You need Git and Python 3.12. These commands are for Mac or Linux.

```bash
git clone https://github.com/nielsen-daenuwy/hk-momentum.git
```

```bash
cd hk-momentum
```

```bash
python3.12 -m venv .venv
```

```bash
.venv/bin/pip install -r requirements.txt
```

Run the tests. All should pass.

```bash
.venv/bin/python -m pytest
```

Run a real scan (a few minutes, needs internet):

```bash
.venv/bin/python -m scanner.run
```

View the page at http://localhost:8791:

```bash
.venv/bin/python -m http.server 8791 --directory site
```

**Before committing**, undo the data files your local scan changed:

```bash
git restore site/data cache
```

## Publishing a change

1. Pull the latest version.
2. Make the change and run the tests.
3. Commit only the files you meant to change, then push (or open a pull request).
4. Check the **Actions** tab on GitHub for a green tick, then check the live site.

If something breaks, revert your commit and push again.

A red run does not always mean broken code. The scan also fails on purpose when the latest prices are not available yet. Open the **Scan** step to see why.

## Where things stand

- **Not backtested.** Nothing shows these picks make money. Do not describe them that way.
- **No track record yet.** Logging each day's picks and their results is the next useful thing to build.
- **Results warnings are incomplete.** Yahoo misses some dates.
- **GitHub often starts scheduled runs hours late.** The page shows a warning when data is old.
- **Data terms are unresolved.** HKEX's [terms of use](https://www.hkex.com.hk/Global/Exchange/Terms-of-Use?sc_lang=en) restrict automated access, and the scan downloads HKEX's stock list. Yahoo data is unofficial. Discuss this with the owner before adding any new data source or promoting the site.

Agree changes to factor weights or thresholds with the owner first, and avoid tuning them to make a favourite stock appear.
