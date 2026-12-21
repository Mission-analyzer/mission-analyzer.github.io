---
title: "How to prepare your own area for the Mission Analyzer simulator: map and 3D landmarks"
description: "How to prepare the map, ground model and 3D landmarks of your own country or region for the Mission Analyzer fixed-wing UAV simulator."
date: 2026-12-19
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions/24
---

Mission Analyzer was born in Ukraine, and almost all of its flights so far have been over Kyiv. But the simulator is not tied to Ukraine: nearly all the data it uses to build the world around the drone is global. This article covers what works in any country right away, what so far exists only for Ukraine, and how to prepare your own area step by step: the map, and the landmarks an operator uses to recognise the terrain in the camera.

We are at the very beginning of the road. The simulator has hardly flown outside Ukraine, so every flight in a new country is valuable to us. Try it and ask questions in the comments — we will do our best to answer.

![My map as an example: the Ground model layer around Kyiv on the Maps & 3D tab](/images/ground_model.jpg){: width="1920" height="990"}

*My own map as an example: the Maps & 3D tab with the Ground model layer around Kyiv. Green squares are prepared and stored on the flash drive; red squares are where the ground model is still missing for the loaded mission ("6 missing for mission" in the summary below). In your country it works the same way: select your area with the right mouse button, download it and build the ground model.*

## Why prepare the map in advance

The simulator is designed to fly without internet: everything the camera sees and everything you can collide with is stored next to the program. So the flight area is downloaded and processed once on the **Maps & 3D** tab; after that it stays on the flash drive, and every later flight in that area starts immediately.

Preparation is more than downloading. The program:
- aligns roads, water and buildings to the satellite image (the offset between sources reaches 40 m);
- fits airfield runways to their markings in the imagery;
- builds the **ground model**: terrain without buildings and forest, level roads and water, the airfield as a flat table, bridges with decks at their real height.

The camera, collision checks and the ArduPlane SITL autopilot all use the same ground: you can only hit what is drawn.

## What works in any country

| Layer | Source |
|---|---|
| Satellite imagery | Google |
| Terrain | NASA SRTM, FABDEM (terrain without buildings and forest) |
| Forest height | ETH Global Canopy Height 2020 |
| Land cover (for the thermal imager) | ESA WorldCover |
| Buildings with heights, roads, railways, water, bridges | Overture Maps (OpenStreetMap, Microsoft, Google, Esri) |
| Power lines, masts, chimneys, cranes | OpenStreetMap |

Quality depends on the country. Where OpenStreetMap is detailed, buildings and roads are more accurate. Where it is sparse, there are more buildings detected by neural networks from imagery, without a known height: the program estimates the height from the building's footprint area.

## Preparing the map step by step

1. **Open the Maps & 3D tab.** A green square means the layer's data is already on the flash drive; red means it is missing for the loaded mission.
2. **Select the area around the route with the right mouse button**, not the whole route: the fewer squares, the faster. Before downloading, the program shows how much space the data will take.
3. **Download the layers:** terrain, forest, land cover, buildings, roads and water, obstacles, airfields. The **All layers** checkbox downloads everything at once.
4. **Build the ground model.** Select the Ground model layer and press **Download for mission**. No internet is needed; on a weak laptop it takes about a minute per square. Wait until no red squares are left. Without the ground model the camera computes the ground in flight from SRTM: slower, and with bumps in cities.
5. **Imagery alignment** — only if you see a mismatch in flight (a building standing on a road or on water). After it, rebuild the ground model: the neighbouring squares will be recalculated.

## 3D landmarks: what the operator recognises in the camera

At low altitude the operator navigates not by the map but by what he sees: a bridge over a river, a railway station, a church, a high-rise, a monument. So terrain and buildings alone are not enough — you need landmarks that can be recognised from the aircraft. The more of them, the closer a simulated flight is to a real one.

- **Bridges** are built by the program itself from Overture and OpenStreetMap data: with decks, piers and spans, at their real height above the water or the road. This works in any country once the ground model is prepared. Bridges can be given names; the names are kept in the bridge catalog.
- **Ordinary buildings** are drawn as volumes over their footprints, with real heights from the data.
- **Characteristic buildings and structures** — stations, churches, monuments, high-rises — are kept in the landmark catalog `geodata/monuments.geojson`. **So far it exists only for Kyiv.** It is an open format: GeoJSON with OpenStreetMap Simple 3D Buildings properties, editable in QGIS or on geojson.io. A landmark is drawn from OpenStreetMap building parts (blocks, towers, domes, roof shapes), from its own 3D model (.glb, .gltf, .obj) or as a simplified figure. It is visible in the camera and on the map, and hitting it counts as a collision.

In other cities characteristic buildings currently look like ordinary buildings: a volume over the footprint with its real height. If you want to see the landmarks of your city, send us the name, coordinates, height and, if you have one, a 3D model or a link to the building in OpenStreetMap. We will add them to the catalog with credit to the author. The more landmarks and bridges, the better. If a bridge in your area is drawn wrong or needs a name — write to us.

## What so far exists only for Ukraine

- **Airfield catalogs** (Ukraine, Belarus) and the **bridge catalog** (Ukraine). **3D landmarks** — characteristic buildings and structures — only for Kyiv. In other countries airfields and bridges come from OpenStreetMap and Overture data, and runways are fitted to the imagery. The catalogs are open and growing — send the data for your country.
- **Interface language** — Ukrainian and English. Another language can be added on request.

## Found a mistake? Mark it right in flight

Pause the simulation, press **L** (rangefinder) and click the problem spot in the camera picture. The point's coordinates and what lies there according to the program's data — building, water, road, bridge — go to the `sim_commands.log` file. Send us the log: it lets us find the cause without flying again.

(c) Serhii Horbachevskyi, s.gorbi@gmail.com
