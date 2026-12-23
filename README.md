# Multi-Stop Route CSV Template & Validator

A clean, zero-dependency CSV schema and Python validator to prepare delivery, courier, and field service stop lists before running batch route optimization.

## Why Teams Move Beyond Google Maps 10 Stops

Google Maps works well for quick errands, but it caps standard routes at **10 stops total** (origin plus 9 waypoints) and does not reorder intermediate stops automatically. Once a daily manifest grows past a dozen drop-offs, dispatchers switch to batch route optimization using a clean CSV file. For a practical walkthrough of splitting or replacing multi-stop Google Maps links, see this guide on [bypassing the Google Maps 10-stop limit](https://routeplanpro.com/google-maps-10-stop-limit).

## Standard CSV Schema

| Column | Required | Format / Example | Purpose |
| --- | --- | --- | --- |
| `stop_name` | Yes | `Customer #101 - Oak Cafe` | Label shown on driver manifest |
| `address` | Yes | `1200 S Congress Ave, Austin, TX 78704` | Full street address, city, state & ZIP |
| `time_window` | No | `09:00-11:00` | Earliest and latest arrival window |
| `service_minutes` | No | `10` | Expected dwell time on site |
| `priority` | No | `high` / `normal` | Flag urgent stops before dispatch |
| `notes` | No | `Ring back buzzer` | Gate codes or drop-off instructions |

## Sample 5-Row CSV

```csv
stop_name,address,time_window,service_minutes,priority,notes
Depot Start,500 E 4th St Austin TX 78701,08:00-08:30,5,high,Load morning crates
Oak Street Cafe,1200 S Congress Ave Austin TX 78704,08:30-10:00,10,high,Side alley delivery
Barton Hardware,1801 Barton Springs Rd Austin TX 78704,09:00-12:00,15,normal,Ask for Mike at dock
Zilker Florist,2100 Lamar Blvd Austin TX 78704,10:00-13:00,8,normal,Keep upright
Mueller Market,1900 Aldrich St Austin TX 78723,11:00-14:00,12,normal,Check in at receiving
```

See `sample-delivery-stops.csv` for a full 10-stop example in Austin, TX.

## Python Validator (Zero External Dependencies)

Save this as `validate_stops.py` and run `python3 validate_stops.py sample-delivery-stops.csv` to catch missing or duplicate addresses before uploading:

```python
import csv
import sys

def validate(path):
    seen = set()
    issues = []
    with open(path, newline="", encoding="utf-8") as f:
        for i, row in enumerate(csv.DictReader(f), start=2):
            addr = (row.get("address") or "").strip()
            if not addr:
                issues.append(f"Row {i}: missing address")
                continue
            key = addr.lower()
            if key in seen:
                issues.append(f"Row {i}: duplicate address ({addr})")
            seen.add(key)
    print(f"Checked {len(seen)} unique stops; {len(issues)} issue(s) found.")
    for item in issues:
        print(" -", item)

if __name__ == "__main__":
    validate(sys.argv[1])
```

## Importing Into a Route Optimizer

Once validated, upload the cleaned file directly into a browser-based [CSV route planner](https://routeplanpro.com/csv-route-planner) to geocode pins and sequence stops around real constraints. Teams running daily manifests can also review the [delivery route planner workflow](https://routeplanpro.com/delivery-route-planner) for round-trip depot routing and turn-by-turn leg exports.

With [RoutePlanPro](https://routeplanpro.com/), you can plan and optimize up to **15 stops without login**, **20 stops with free Google sign-in**, or up to **500 stops** with a $4.99 Day Pass or $19/mo Personal plan.
