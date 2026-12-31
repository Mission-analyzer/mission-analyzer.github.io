---
title: "Line features: how to recognise terrain from 60 metres"
description: "A line leads, a line limits, a crossing gives a fix: low-altitude visual navigation by roads, railways and rivers, and how a pilot and a navigator can practise it in a UAV simulator."
date: 2026-12-31
image: /images/line-features/crossroads_and_railway_70m.jpg
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions/14
---

At 50 metres per second a UAV covers a kilometre in 20 seconds. At an altitude of 60 metres, all the camera shows in that time is a few roofs, a tree line and a stretch of road. Where are you now? This article is about answering that question from the lines on the ground, and about learning to do it in a simulator.

## Three kinds of landmarks

Visual navigation sorts landmarks by shape. Each kind is useful in its own way:

| Kind | Examples | What it is for | Weak point |
|---|---|---|---|
| Line features | road, railway, river, power line | leading and limiting | does not tell you where along the line you are |
| Point features | bridge, tower, church, chimney, petrol station | pinning down the position | easy to fly past |
| Area features | lake, forest, town | flying from one to the next, the overall picture | cannot be seen whole from low altitude |

From high up you see all three at once. Down low it gets harder: a lake shrinks to a strip, a town to the nearest row of houses, and a point is easy to miss. A line that crosses your path is hard to overlook, so lines are a good place to start.

## Three rules of the line

**A line leads.** If you fly along a road, you don't have to find yourself on the map every second. It is enough not to lose the road.

![A road across fields and a power line crossing it, camera at 60 metres](/images/line-features/road_along_60m.jpg){: width="1280" height="720"}
*The road leads ahead, and the power line above it already gives a position*

**A line limits.** Pick a river or a railway just beyond your turning point. If you see it, you have already passed the turn.

**A crossing gives a fix.** A road alone won't tell you which kilometre you are at. A junction, a bridge or a level crossing will.

![A crossroads with a railway track and a turning loop next to it, camera at 70 metres](/images/line-features/crossroads_and_railway_70m.jpg){: width="1280" height="720"}
*There are many crossroads. One with a track running along the road and a turning loop beside it is hard to confuse with another*

Hence a simple habit: remember a combination, not a single object. "A bridge" is a weak landmark. "Two bridges side by side, rail and road, with a red roof behind them" is a strong one.

## Why this needs real data

You can only learn to navigate where the lines are in their true places. An invented city is remembered just as well as a real one, and that is the worst part: the pilot will wait for a landmark that does not exist.

While building the terrain for Mission Analyzer, we found that open data cannot be taken on trust either:

- **Roads are shifted.** In places the map lines don't match the satellite image, and the error reaches 30 metres. The asphalt ended up on the forest next to the road. Now the program aligns roads, railways and runways to the image by itself.
- **Heights are wrong.** The Great Lavra Bell Tower in Kyiv was 8 metres tall in OpenStreetMap instead of 96.5. On a map that is a trifle, but in the camera the main landmark was gone.
- **An image is not enough.** It shows roofs from above, while the camera looks sideways and sees walls, masts and bridges. That is why everything that has height is three-dimensional in our simulator.

Point features are collected in separate [catalogs](/posts/uav-simulator-landmark-catalogs.html): airfields, TV towers, petrol stations, truck lay-bys.

## How to practise it

A good training route is Hostomel to Bila Tserkva and back, about 90 km in a straight line, or half an hour of flight. Mission Analyzer has a prepared map for it, so no network is needed in flight.

There is more than one way to get there, and each crew can choose its own:

- **along the Kyiv–Odesa highway:** plenty of landmarks, with interchanges and petrol stations giving fixes, but plenty of look-alike places too;
- **along the railway:** the line is hard to confuse with another, and stations and level crossings come in a known order;
- **from lake to lake:** these are area features. You fly from one to the next and rely on heading and time in between.

There is no right answer. It is worth flying all three and comparing where it was easier to get lost.

### Step 1. The mission

The route can be laid out in Mission Planner. Turning points are best placed where they are easy to recognise from the air: at a crossroads, by a bridge, on a shore.

### Step 2. The navigation log

From the mission, the pilot and the navigator prepare a navigation log together: what to do on each leg and what should appear in the camera. A cruise speed of 50 m/s is convenient, because the time is easy to work out in your head: 1 km in 20 seconds, 3 km in a minute. A made-up example:

| Leg | Heading | Speed | Altitude | Time | Landmark |
|---|---|---|---|---|---|
| 1 | 195° | 50 m/s | 60 m | 2:00 (6 km) | crossroads, petrol station on the right |
| 2 | 180° | 50 m/s | 60 m | 3:00 (9 km) | railway bridge over a river |
| 3 | 210° | 50 m/s | 80 m | 1:20 (4 km) | lake, dam on the near shore |

Time is calculated from ground speed. With a headwind the landmark will appear later, with a tailwind earlier.

### Step 3. Flying as a crew

The simulator is flown by a crew of two, and both watch the camera:

- **The pilot** flies the aircraft and holds speed, altitude and heading.
- **The navigator** helps with orientation and calls out the next leg: heading, speed, altitude and landmark.

**Only the navigator keeps the time.** The pilot is not distracted by the clock.

If the time is up and the landmark is not there, the crew has to work out what happened: the wind, an error in the log, or something similar taken for the landmark. This is exactly what a simulator lets you learn without risking an aircraft.

### Step 4. The way back

From Bila Tserkva to Hostomel the route is the same but looks different: the petrol station is now on the left, and the bridge comes into view from the other bank. The return flight needs its own log.

### Step 5. From the day camera to the night camera

It is better to start with the day camera, in colour. Once the route goes smoothly, move on to the night camera, that is, the thermal one. There are no colours in it, and roads and water look different. The lines remain, and they are what to rely on.

![Bridges over the Dnipro in the thermal camera at 60 metres](/images/line-features/bridges_thermal_60m.jpg){: width="1280" height="720"}
*Thermal camera: no colours, but the embankment, the bridges and the shore can still be read*

## Not only for UAVs

Helicopters fly at the same altitudes and along the same lines. There is no helicopter in the program, and it won't teach you to fly one. But you can fly a future route in advance at the right altitude and remember which bridge to turn at.
