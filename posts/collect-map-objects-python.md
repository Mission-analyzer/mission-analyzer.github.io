---
title: "Collecting map objects with Python: OpenStreetMap, Overture and checking the result"
description: "How to collect map objects with Python: water towers from OpenStreetMap, a query to Overture Maps with DuckDB, a folium map, Excel, and how to check that the data is true."
date: 2027-01-02
image: /images/collect-map-objects/elevator_photo_before_after.jpg
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions
---

Masts, water towers and grain elevators are what a pilot navigates by at low altitude. To put them on a map, you first have to collect them. This article shows how to do that in Python, with short scripts you can run yourself. It also shows why downloading the data is only half of the job.

The Python examples were run on 2 January 2027 with Python 3.13.

## Don't scrape the page, ask the map

Reading objects off a map website page by page makes no sense. The data behind most maps can be had directly:

| Source | What it gives you | How to get it |
|---|---|---|
| OpenStreetMap | everything volunteers have mapped, with detailed tags | Overpass API, a query for one area |
| Overture Maps | buildings, roads and structures of the whole world in one format | files in the cloud, a query with DuckDB |
| Official open data | registers, statistics, boundaries | a file from the publisher's website |

For the examples below you need these libraries. On Windows:

```
python -m venv parser
parser\Scripts\activate
pip install requests shapely duckdb folium pandas openpyxl ijson
```

## Water towers in one area

This script asks OpenStreetMap for water towers, removes duplicates, checks the coordinates and saves a GeoJSON file. You can open the file in QGIS or on geojson.io.

```python
import json
import time
from pathlib import Path

import requests
from shapely.geometry import Point, box

API = "https://overpass-api.de/api/interpreter"
AREA = (50.00, 31.25, 50.25, 31.50)                  # south, west, north, east
RAW = Path("towers_raw.json")
OUT = Path("water_towers.geojson")

QUERY = f"""
[out:json][timeout:60];
(
  nwr["man_made"="water_tower"]{AREA};
  nwr["man_made"="tower"]["tower:type"="water"]{AREA};
);
out center tags;
"""

def download():
    if RAW.exists():                                 # already downloaded: leave the server alone
        return json.loads(RAW.read_text(encoding="utf-8"))
    for attempt in range(4):
        r = requests.post(API, data={"data": QUERY}, timeout=90,
                          headers={"User-Agent": "my-parser/1.0"})
        if r.status_code == 200:
            RAW.write_text(r.text, encoding="utf-8")
            return r.json()
        time.sleep(10 * (attempt + 1))               # server is busy: wait longer
    r.raise_for_status()

def main():
    south, west, north, east = AREA
    frame = box(west, south, east, north)            # shapely takes longitude first
    seen, features, dropped = set(), [], 0
    for el in download()["elements"]:
        pos = el.get("center", el)
        lon, lat = pos["lon"], pos["lat"]
        key = (round(lon, 4), round(lat, 4))         # within ~10 m: the same tower
        if key in seen or not frame.covers(Point(lon, lat)):
            dropped += 1
            continue
        seen.add(key)
        features.append({"type": "Feature",
                         "geometry": {"type": "Point", "coordinates": [lon, lat]},
                         "properties": {"osm": f"{el['type']}/{el['id']}",
                                        "height": el.get("tags", {}).get("height")}})
    data = {"type": "FeatureCollection", "features": features}
    OUT.write_text(json.dumps(data, ensure_ascii=False, indent=1), encoding="utf-8")
    no_height = sum(f["properties"]["height"] is None for f in features)
    print(f"Towers: {len(features)}, dropped: {dropped}, without height: {no_height}")

main()
```

Result:

```
Towers: 9, dropped: 1, without height: 9
```

The last number is more useful than the first. Not one of the towers has a height, so you have to find it elsewhere or say honestly that it is assumed.

Note the query: it looks for two different tags. Mappers describe the same thing in different ways, and the section on checking shows what happens if you forget about it.

To take your own area, change the four numbers in `AREA` and delete `towers_raw.json`. Split a large area into parts: the Overpass server is shared and free.

## A query to the whole world

Overture Maps is far too large to download for the sake of one town. DuckDB reads only the pieces it needs straight from the cloud:

```python
import duckdb

con = duckdb.connect()
con.sql("INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs; SET s3_region='us-west-2'")
print(con.sql("""
    SELECT class, count(*) AS n
    FROM read_parquet('s3://overturemaps-us-west-2/release/2026-12-16.0/theme=base/type=infrastructure/*')
    WHERE bbox.xmin BETWEEN 31.25 AND 31.50 AND bbox.ymin BETWEEN 50.00 AND 50.25
    GROUP BY class ORDER BY n DESC LIMIT 5
"""))
```

For a square near Kyiv the answer came in 4 seconds: 366 power line towers, 76 fences, 62 gates, 46 bridges and 41 piers.

The date in the address is the release. New ones come out regularly and old ones are removed, so take the current date from the Overture Maps website.

If you already have a huge GeoJSON on disk, don't load it whole. `ijson` reads it one object at a time:

```python
import ijson

n = 0
with open("big.geojson", "rb") as fh:
    for feature in ijson.items(fh, "features.item"):
        if feature["properties"].get("man_made") == "water_tower":
            n += 1
print("Towers:", n)
```

## Look at the result on a map

A table hides mistakes, a map shows them. A point in the middle of the sea stands out at once.

```python
import json

import folium

features = json.load(open("water_towers.geojson", encoding="utf-8"))["features"]
points = [f["geometry"]["coordinates"][::-1] for f in features]       # folium takes latitude first

m = folium.Map()
for f, point in zip(features, points):
    height = f["properties"]["height"]
    folium.CircleMarker(point, radius=7, color="green" if height else "red", fill=True,
                        tooltip=f["properties"]["osm"]).add_to(m)
m.fit_bounds(points)
m.save("map.html")
print("Points on the map:", len(points))
```

Open `map.html` in a browser. You can move and zoom the map, and hovering over a point shows its OpenStreetMap number.

![Water towers near Pereiaslav on a folium map](/images/collect-map-objects/water_towers_folium_map.jpg){: width="1280" height="1120"}
*Seven of the nine towers found. Red means the height is unknown. Map © OpenStreetMap contributors*

## Why you can't take the data at its word

Here are three cases from our work on the map for Mission Analyzer.

### The data was there but got lost

There are 8,789 water towers on the map of Ukraine, and the program did not recognise a single one. It looked for the tag `man_made=tower`, while water towers have their own: `man_made=water_tower`. There was no error message. The program simply skipped them.

**Lesson:** count what you drop as well as what you find, and look through it.

### The data was there but it was something else

An automatic search found 153 grain elevators in Ukraine. After merging repeats and checking against satellite images, 112 were left. Some of the "silos" turned out to be fuel tanks, which look almost the same from above.

![Grain silos and storage tanks in the port of Rotterdam seen from above](/images/collect-map-objects/silos_vs_tanks.jpg){: width="1280" height="635"}
*1: grain silos. 2: storage tanks in the port of Rotterdam. Same scale*

**Lesson:** a label in a database is not proof. Check at least part of the records with your own eyes.

### The data was correct but incomplete

An elevator near Pereiaslav had long been on the map. But eleven of its silos were recorded simply as buildings, and five more were missing from the buildings altogether. The program drew what it was given: round little houses with windows.

![Grain elevator near Pereiaslav: satellite image, before and after checking the data](/images/collect-map-objects/elevator_photo_before_after.jpg){: width="1280" height="1580"}
*1: satellite image. 2: what the program drew from the source data. 3: after checking*

**Lesson:** compare the whole picture, not just single records. A table with eleven rows looks fine until you see that there are sixteen silos.

## Checks a script can do for you

```python
import pandas as pd

df = pd.DataFrame({"name": ["Tower", "Tower", "Chimney", None],
                   "lat": [50.05, 50.05, 31.40, 50.12],
                   "lon": [31.40, 31.40, 50.05, 31.45]})

print("Duplicates:", df.duplicated().sum())
print("Empty names:", df["name"].isna().sum())
outside = df[~(df["lat"].between(44, 53) & df["lon"].between(22, 41))]
print("Outside Ukraine:", len(outside))
```

The third row shows the most common mistake in map data: latitude and longitude swapped. GeoJSON and `shapely` put longitude first, while people and most maps write latitude first.

It also helps to keep the gaps in plain sight. This script gives every type of object its own Excel sheet, puts the date in the file name and collects everything without coordinates on a separate sheet:

```python
from datetime import date

import pandas as pd

df = pd.DataFrame([
    {"name": "Elevator, Hlobyne",      "type": "elevators", "lat": 49.39, "lon": 33.26},
    {"name": "Elevator, Uman",         "type": "elevators", "lat": None,  "lon": None},
    {"name": "Tower, Liski",           "type": "water towers", "lat": 50.09, "lon": 31.49},
    {"name": "Trubizh bridge",         "type": "bridges", "lat": None, "lon": None},
])
df["Has coordinates"] = df[["lat", "lon"]].notna().all(axis=1).map({True: "yes", False: "no"})

path = f"objects_{date.today():%Y-%m-%d}.xlsx"
with pd.ExcelWriter(path, engine="openpyxl") as book:
    df.to_excel(book, sheet_name="All", index=False)
    for kind, part in df.groupby("type"):
        part.to_excel(book, sheet_name=kind[:31], index=False)        # sheet names: up to 31 characters
    missing = df[df["Has coordinates"] == "no"]
    missing.to_excel(book, sheet_name="No coordinates", index=False)

print(path, pd.ExcelFile(path).sheet_names)
print("No coordinates:", len(missing), "of", len(df))
```

The last sheet is your to-do list. And files with dates let you see how the data changes from week to week.

## Where OSINT begins

OSINT is intelligence from open sources. It sounds grand, but most of it is what you have just read: collecting open data and checking it. A script only brings raw material. OSINT begins with the question "how do we know this is true?".

There are four things to check. Here they are on the same elevator near Pereiaslav:

1. **Source.** Who published it first? This is a record in OpenStreetMap made by a volunteer, so for now it is only an assumption.
2. **Date.** When was it recorded? The satellite image shows a border between two halves with different light and field colour. It is stitched together from different dates, so it says nothing about a particular day.
3. **Place.** Do the surroundings match? The river bank, the road along the field and the blue roofs are all where the map has them.
4. **Second confirmation.** Is there an independent source of another kind? People drew the map, a satellite took the picture, and both show sixteen round silos in the same spot.

Only then does the record go into the catalog, with its source and the date of the check next to it. Silo heights cannot be learned this way, so they carry an honest note: calculated from the diameter.

Open data has its limits too. If something can be found, that does not mean it should be collected and published. Don't build files on private people. Don't publish the positions or movements of troops: in Ukraine this is a criminal offence under Article 114-2 of the Criminal Code.

## If the data is only on a website

Sometimes there is neither an API nor a file to download. Then you do have to read pages:

| Situation | Library |
|---|---|
| an ordinary page | `requests` and `beautifulsoup4` |
| a ready-made table on a page | `pandas`, the `read_html` function |
| the page is empty without JavaScript | `playwright` |
| thousands of pages | `scrapy` |

Before you start, press F12, open the Network tab and reload the page. Quite often the site itself loads its data as ready-made JSON, and then there is nothing to scrape.

And a few rules of good manners:

- read `robots.txt` and the terms of the site;
- make pauses and keep what you have downloaded on disk;
- if a site asks you to log in or prove you are human, don't work around it, ask the owner for the data;
- name your sources. OpenStreetMap data comes under the ODbL licence and requires attribution.

## What next

How the collected objects become catalogs is described in the article on [landmark catalogs](/posts/uav-simulator-landmark-catalogs.html). And [this one](/posts/line-features-uav-navigation.html) explains how to recognise terrain by them in flight.
