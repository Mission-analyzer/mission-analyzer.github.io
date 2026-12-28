---
title: "Night flight in Mission Analyzer: the Moon, street lights and windows"
description: "Night mode in a fixed-wing UAV simulator for ArduPilot SITL: the real Sun and Moon by date, time and position, street lights and lit windows. With a short Python example."
date: 2026-12-28
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions
---

Starting with version 1.1.8, the simulator has night, the Sun and the Moon. There is a new "Time of day" slider: move it, and morning, day, dusk or night falls in the aircraft camera.

Why we need this. We fly low and navigate by landmarks on the ground, and at night the landmarks are different. A river goes dark and a forest merges with the field, while lit streets, railway stations and the red lights on tall buildings stand out. A route that is easy to read by day has to be learned again at night, and it is better to do that in a simulator.

![The same view of Kyiv in the simulator by day, in the evening and with the city lights off](/images/night/kyiv_day_night_en.jpg){: width="1240" height="1320"}

## The Moon and the Sun are where they should be

The positions of the Sun and the Moon are calculated from the date, the time and the aircraft's coordinates. The date comes from the Analysis tab; if it isn't set there, today's date is used.

- **The Moon is real.** It rises and sets on time, with the right phase and tilt. If there is a half Moon over your area on that date, the camera shows the same half Moon.
- **Moonlight works.** Under a high full Moon you can make out the ground and the slopes; without the Moon there is almost nothing to see outside the city. The phase is worth considering when you plan a flight.
- **The Sun blinds the camera.** A low Sun in the frame washes the picture out. If your approach to the target goes straight into the Sun, you will see it before the flight.
- **There are stars, but only for looks.** This is not a star map, and you can't navigate by them.

## How it is calculated

![Eight phases of the Moon over Kyiv calculated by the simulator, with date, time, azimuth and elevation](/images/night/moon_phases_kyiv_en.png){: width="1480" height="960"}

The Moon needs no internet connection and no database, a short formula is enough. It takes the time and the coordinates and returns the azimuth, the elevation and the lit fraction of the disc. This code is self-contained, so you can copy it and run it:

```python
import math
from datetime import datetime, timezone

def moon(t, lat, lon):
    """Azimuth, elevation (deg) and lit fraction 0..1. Accuracy about 0.3 deg."""
    d = (t - datetime(2000, 1, 1, 12, tzinfo=timezone.utc)).total_seconds() / 86400
    s = lambda a: math.sin(math.radians(a))
    M, Ms = 134.963 + 13.064993 * d, 357.529 + 0.98560028 * d      # Moon and Sun anomalies
    D, F = 297.850 + 12.190749 * d, 93.272 + 13.229350 * d         # elongation, latitude argument
    lam = (218.316 + 13.176396 * d + 6.289 * s(M) + 1.274 * s(2*D - M) + 0.658 * s(2*D)
           + 0.214 * s(2*M) - 0.186 * s(Ms) - 0.114 * s(2*F))
    beta = 5.128 * s(F) + 0.281 * s(M + F) + 0.278 * s(M - F) + 0.173 * s(2*D - F)
    sun = 280.460 + 0.9856474 * d + 1.915 * s(Ms) + 0.020 * s(2*Ms)
    l, b, e = map(math.radians, (lam, beta, 23.4393))
    ra = math.atan2(math.sin(l) * math.cos(e) - math.tan(b) * math.sin(e), math.cos(l))
    dec = math.asin(math.sin(b) * math.cos(e) + math.cos(b) * math.sin(e) * math.sin(l))
    H = math.radians(280.46061837 + 360.98564736629 * d + lon) - ra
    p = math.radians(lat)
    el = math.asin(math.sin(p) * math.sin(dec) + math.cos(p) * math.cos(dec) * math.cos(H))
    az = math.atan2(-math.sin(H) * math.cos(dec),
                    math.sin(dec) * math.cos(p) - math.cos(dec) * math.sin(p) * math.cos(H))
    lit = (1 - math.cos(b) * math.cos(l - math.radians(sun))) / 2
    return math.degrees(az) % 360, math.degrees(el) - 0.95 * math.cos(el), lit

az, el, lit = moon(datetime(2027, 1, 22, 20, 0, tzinfo=timezone.utc), 50.45, 30.52)
print(f"azimuth {az:.0f}, elevation {el:.0f}, lit {lit:.0%}")
# azimuth 122, elevation 47, lit 100%
```

This is the full Moon of 22 January 2027 at 22:00 Kyiv time, the fourth Moon in the picture.

I compared all eight dates with the ephem astronomy library: azimuth and elevation agree within half a degree, the lit fraction within 0.2%.

**Nobody draws the phase.** There are no separate pictures for a crescent or a half Moon. In the simulator the Moon is a sphere, and for every point of the disc the GPU checks whether it is turned to the Sun:

```glsl
vec3 n = q.x * r + q.y * u - sqrt(1.0 - dot(q, q)) * moon;   // point on the sphere
float lit = smoothstep(-0.02, 0.22, dot(n, sund));           // is it turned to the Sun?
```

So the phase and the tilt of the crescent come out right by themselves, for any date and any place.

## The city at night

- **Street lights** stand where OpenStreetMap has them and light the road below. The ones on bridges stand on the bridge deck.
- **Street lights follow the city's schedule.** For Kyiv it is 19:00 to 07:00.
- **Windows:** many are lit in the evening, only a few late at night.
- **Red lights** are on for buildings of 75 metres and taller. You can see them from several kilometres away.
- **Vehicles drive with headlights on,** and the windows of the commuter train are lit.

There is also a "City lights" checkbox. Clear it, and the city goes dark: only the red lights, the headlights and the Moon remain. This way you can check a route over a city without lighting.

## How to try it

1. Start a simulation and turn on the aircraft camera.
2. Set the "Time of day" slider to 21:00.
3. To see the Moon, enter a date close to the full Moon on the Analysis tab and fly towards it.
4. Clear "City lights" and compare.

The night picture needs a graphics card, because it is drawn by the GPU camera.

If something at night looks different from what you see outside your window, please write in the comments, ideally with a screenshot.

(c) Serhii Horbachevskyi, s.gorbi@gmail.com
