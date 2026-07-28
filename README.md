# flipkart-pin-checker

Scan a Flipkart product's delivery availability across **every pincode in India** (all 19,300 of them) in about 15 minutes.

Flipkart's pincode checker only answers one question: "can I get it at *my* pin?" But some sellers region-lock their stock — the product is sitting in a warehouse, in stock, and only ships to a handful of districts. The product page just says "not deliverable" and never tells you it *is* deliverable 300km away. This tool flips that around: give it a product URL and it tells you everywhere in India the product actually ships to.

## Why this exists

I wanted a Ricoh GR III. Flipkart said not deliverable at every pin I tried. Turns out:

- The regular GR III listing was **out of stock at all 19,300 pins** (Ricoh discontinued it in July 2025 — that listing is never coming back).
- The GR III **HDF** listing was **in stock the whole time** — but the seller only ships it to **581 pincodes**, all in Tamil Nadu, Puducherry and southern Andhra Pradesh. One Chennai-region warehouse, regional delivery only.

No amount of manually poking the pincode box would have found that. A full scan found it in 15 minutes. See [`examples/`](examples/) for the actual scan output.

## How it works

No browser, no Selenium. The scanner talks to the same internal API the Flipkart website uses:

```
POST https://1.rome.api.flipkart.com/api/4/page/fetch
{"pageUri": "/product-slug/p/itm...", "locationContext": {"pincode": "600045"}}
```

The response carries two separate signals that the site UI mashes together:

| Field | Meaning |
|---|---|
| `availabilityStatus` | national stock flag — `OUT_OF_STOCK` here means no pin will ever work |
| `serviceable` | per-pincode flag — this is the region lock |
| `slaText` | promised delivery date when serviceable |

Distinguishing those two is the whole point: a product that's nationally out of stock is a lost cause, but `IN_STOCK` + `serviceable: false` at your pin means the stock exists and a scan will find the pins that work.

Runs on the Python standard library only — nothing to install.

## Usage

```bash
# quick sanity check on a few pins
python3 flipkart_pin_scanner.py "<product url>" --pins 110001,560001,600045

# one pin per state (~36 requests, a few seconds)
python3 flipkart_pin_scanner.py "<product url>" --mode state

# one pin per district (~750 requests, about a minute) — start here
python3 flipkart_pin_scanner.py "<product url>" --mode district

# every pincode in India (~19,300 requests, ~15 min)
python3 flipkart_pin_scanner.py "<product url>" --mode full

# full scan limited to states you care about
python3 flipkart_pin_scanner.py "<product url>" --mode full --states "TAMIL NADU,KARNATAKA"
```

Results stream into `scan_results.csv` (`--out` to change) with pincode, state, district, status and promised delivery date, plus a by-state summary at the end. Interrupted scans resume where they left off — already-scanned pins are skipped on rerun.

### Options

| Flag | Default | What it does |
|---|---|---|
| `--mode` | `district` | `state` / `district` / `full` — sampling granularity |
| `--pins` | — | comma-separated pins, overrides `--mode` |
| `--states` | all | limit scan to these states |
| `--out` | `scan_results.csv` | output file (also the resume checkpoint) |
| `--workers` | 8 | concurrent requests |
| `--delay` | 0.15 | per-worker jitter between requests, seconds |

### Reading the results

| Status | Meaning |
|---|---|
| `SERVICEABLE` | deliverable at this pin, delivery date in the last column |
| `NOT_SERVICEABLE` | not deliverable here — check the last column: `OUT_OF_STOCK` there means the listing has no stock nationally |
| `UNKNOWN_PIN` | Flipkart doesn't recognise this pincode |

Tip: run `--mode district` first. If every district comes back `NOT_SERVICEABLE` with `OUT_OF_STOCK`, the listing is dead nationally and a full scan is pointless. Also worth checking whether the product has sibling listings (colour variants, special editions) — stock often lives on a different listing than the one you found.

## Pincode data

`pincode_full.csv` is the official All India Pincode Directory (data.gov.in) — 157k post offices, 19,300 unique pincodes, each mapped to state and district. Bundled so the tool works out of the box.

## Notes

- ~20 requests/sec with 10 workers; responses are gzipped (~20KB each), so a full scan moves ~400MB.
- Unofficial API — Flipkart can change it any time. If everything suddenly returns `PARSE_ERROR`, the response shape changed.
- Retries with exponential backoff on 403/429/5xx. Be reasonable with `--workers`; this is someone else's infrastructure.
- Serviceability is a live snapshot — stock moves, sellers change shipping rules. Rescan before acting on old results.

For personal and educational use.
