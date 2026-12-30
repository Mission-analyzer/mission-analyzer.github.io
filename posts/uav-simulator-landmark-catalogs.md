---
title: "Landmark catalogs in a UAV simulator: from airfields to TV towers, petrol stations and truck lay-bys"
description: "Open landmark catalogs for a fixed-wing UAV simulator: airfields, bridges, TV towers, petrol stations, truck lay-bys and offshore platforms of Ukraine. File naming, GeoJSON format and an example entry."
date: 2026-12-29
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions/28
---

In early December we opened the [airfield catalogs of Ukraine and Belarus](https://github.com/Mission-analyzer/Mission-analyzer-python/discussions/20). Back then it was about one kind of object. Mission Analyzer now has eight kinds of catalogs, and the latest three, TV towers, petrol stations and truck lay-bys, appeared at the end of December.

The list grew along with our flights. High up, an airfield is enough: a concrete runway can be seen from far away. The lower you fly, the smaller the things you recognise a place by: a bridge, a railway station, a petrol station on the highway, trucks at the roadside.

![Map of Ukraine with the national catalogs: 6420 petrol stations, 103 airfields, 102 TV towers, 27 truck lay-bys and 12 offshore platforms](/images/catalogs/catalogs_map_en.png){: width="1600" height="1060"}

## What we have now

| Catalog | What is in it | File |
|---|---|---|
| Airfields | 103 in Ukraine, 22 in Belarus | [`airfields_ua.dat`](https://github.com/Mission-analyzer/Mission-analyzer-python/blob/main/geodata/airfields_ua.dat), [`airfields_by.dat`](https://github.com/Mission-analyzer/Mission-analyzer-python/blob/main/geodata/airfields_by.dat) |
| Bridges | 4 large bridges: three in Kyiv and the Crimean Bridge | `bridges_ua.geojson` |
| City landmarks | more than 60 in Kyiv: stations, churches, monuments, notable buildings | `monuments_kyiv.geojson` |
| Offshore platforms | 12 fixed platforms in the Black Sea | `sea_platforms_ua.geojson` |
| TV towers | 102 towers and masts in Ukraine, 100 m and taller | [`tv_towers_ua.geojson`](https://github.com/Mission-analyzer/Mission-analyzer-python/blob/main/geodata/tv_towers_ua.geojson) |
| Street lighting | when the lights are on in Kyiv, plus lamps missing from the map data | `street_lights_kyiv.geojson` |
| Petrol stations | 6420 across Ukraine | [`fuel_stations_ua.geojson`](https://github.com/Mission-analyzer/Mission-analyzer-python/blob/main/geodata/fuel_stations_ua.geojson) |
| Truck lay-bys | 27 in Ukraine, the list has only been started | [`truck_stops_ua.geojson`](https://github.com/Mission-analyzer/Mission-analyzer-python/blob/main/geodata/truck_stops_ua.geojson) |

The airfield, TV tower, petrol station and truck lay-by catalogs are already in the [project repository](https://github.com/Mission-analyzer/Mission-analyzer-python/tree/main/geodata): click a file name in the table to open it. You can download and use them without the program.

The program builds all other bridges, ordinary houses, roads and power line pylons itself from open maps. A catalog holds what a pilot has to recognise at a glance, or what the open data lacks.

## How the files are named

A file name consists of the kind of object and the place it covers:

- **A national catalog** gets a country code: `ua` for Ukraine, `by` for Belarus. For example, `airfields_ua.dat`, `airfields_by.dat`, `tv_towers_ua.geojson`.
- **A city catalog** gets the name of the city: `kyiv` for Kyiv. For example, `monuments_kyiv.geojson`.

The name tells you at once what is inside and where it is. A new country or city is added as a separate file, so nobody has to touch someone else's list.

## TV towers

![TV towers of different designs in the simulator camera](/images/catalogs/tv_towers.jpg){: width="1100" height="582"}

A TV tower can be seen from farther away than any other landmark. The tallest one, in Kyiv, rises to 385 m, and almost half of the list is taller than 180 m.

- **The towers differ.** Those in Lviv, Khmelnytskyi and Vinnytsia were built to different designs, and you can tell them apart in the camera. The models follow the dimensions of the standard designs. Where the design is unknown, the model is generic.
- **Masts have guy wires.** The wires count as obstacles too, so flying close to a mast is dangerous.
- **Red lights are on at night,** at the top and halfway up.
- **The list shows the present state.** The Kherson tower is not in it, and only the lower part of the Kharkiv tower is still standing.

The position of every tower was checked against satellite imagery.

## Petrol stations

![A petrol station in the simulator camera by day and at night](/images/catalogs/fuel_station_day_night.jpg){: width="2200" height="620"}

A petrol station makes a handy landmark: it stands by the road, has a bright canopy, and at night it is a patch of light on a dark highway.

- **The place and shape are real.** The canopy and the shop are drawn from their outlines in open maps. If there is no outline in the data, a generic canopy is used. That is the case for 811 of the 6420 stations.
- **Brand colours.** For twelve chains the canopy stripe and the price sign have the chain's own colour, so you won't mistake OKKO for BRSM. There are no logos.
- **Lights are on at night** under the canopy, in the shop windows and on the price sign.
- **You can crash into one.** The canopy, the columns, the shop and the sign are obstacles.

## Truck lay-bys

![A truck lay-by next to a highway in the simulator camera](/images/catalogs/truck_stop.jpg){: width="1100" height="620"}

There are few landmarks among the fields, and an asphalt lay-by with two trucks on it stands out from afar. The trucks are different every day, of course, but the lay-by itself stays where it is.

Each of the 27 lay-bys was checked against satellite imagery. You can't crash into the parked trucks yet, they are only a landmark.

## Offshore platforms

![An offshore platform in the simulator camera](/images/catalogs/sea_platform.jpg){: width="960" height="540"}

There is almost nothing to navigate by over the sea, so the list includes 12 fixed platforms. We took only those that stay in the same place in imagery from four different years. The models are generic, a large one and a small one, and the heights are estimates.

## What an entry looks like

Airfields are stored in the apt.dat format, everything else in GeoJSON. Such a file opens in QGIS and on geojson.io. Here is one truck lay-by, with the auxiliary fields left out:

```json
{
  "type": "Feature",
  "geometry": {"type": "Polygon", "coordinates": [[
    [33.4755187, 48.5358073], [33.4756535, 48.535726],
    [33.4765202, 48.5351823], [33.4765973, 48.535395],
    [33.4759836, 48.5357713], [33.4755187, 48.5358073]]]},
  "properties": {
    "name": "М-30, Зелене",
    "ma:trucks": [[33.476457, 48.535435, 313], [33.476218, 48.535582, 313]],
    "ma:source": "OpenStreetMap way/675196832, © учасники OpenStreetMap (ODbL); перевірено за супутниковим знімком 29.12.2026"
  }
}
```

- `geometry`: the outline of the asphalt;
- `name`: the highway and the nearest village;
- `ma:trucks`: where the trucks stand, as longitude, latitude and heading in degrees. Without this field the program puts one truck in the middle;
- `ma:source`: where the data comes from and when it was checked (here in Ukrainian: OpenStreetMap, checked against satellite imagery).

To add a lay-by of your own, an outline and a name are enough.

## Rules that have not changed

- **One kind of object in one place, one catalog.** There is no second list that contradicts the first.
- **The source is always given.** If a height or a size is an estimate, the entry says so.
- **Everything works offline.** The catalogs are stored next to the program.

## How you can help

TV towers, petrol stations and lay-bys exist only for Ukraine so far, and city landmarks only for Kyiv. If you know your area, send us:

- a catalog of your country made by the same rules, for example `fuel_stations_pl.geojson`;
- a truck lay-by or another roadside landmark: the coordinates and a few words about what can be seen there;
- a mistake: a station has closed, changed its brand or stands in the wrong place;
- an idea for a catalog we lack. What do you recognise a place by when you fly low?

The new catalogs will be part of version 1.1.8. Petrol stations, lay-bys, outlines and tower positions come from OpenStreetMap and Overture Maps, © OpenStreetMap contributors, ODbL. The tower dimensions come from the descriptions of standard designs on [ukrtvr.org](https://ukrtvr.org/tower).

(c) Serhii Horbachevskyi, s.gorbi@gmail.com
