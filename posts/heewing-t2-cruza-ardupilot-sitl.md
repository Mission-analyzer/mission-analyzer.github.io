---
title: "Heewing T2 Cruza in ArduPilot SITL: a model fitted to real flights"
description: "An ArduPilot SITL aerodynamic model of the Heewing T2 Cruza foam plane, with coefficients fitted to logs of two real flights: JSON, parameters and a hand-launch Lua script."
date: 2026-12-15
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions/23
---

The Heewing T2 Cruza is a popular twin-motor foam plane, widely used for pilot training. I couldn't find a ready-made Cruza model for the ArduPilot simulator (SITL), so I made one and fitted its coefficients to the logs of two real flights.

Our Cruza is slightly modified: it carries a pitot tube from a larger UAV, and the takeoff weight is about 2.5 kg. The model is already connected to Mission Analyzer, but nobody has flown it in the simulator yet. So this post is about the model itself. Everything is below: coefficients, parameters, the launch script and the verification charts.

## A 3D model from code

![Heewing T2 Cruza 3D model built in OpenSCAD](/images/cruza/n0_model3d_en.png){: width="1272" height="660"}

The 3D model was built programmatically from drawing dimensions in OpenSCAD, a CAD tool where you write the model as code instead of drawing it with a mouse. A real airplane is described by curved surfaces; here it is assembled from simple solids:
- the fuselage is a stretched sphere (an ellipsoid) with a blunted nose;
- each wing half is the convex hull of two flattened cylinders: about 285 mm chord at the fuselage and 180 mm at the tip, which gives the taper;
- the tail boom is a cylinder, the tail surfaces are plates.

All dimensions are parameters at the top of the file, and changing one number rebuilds the model. This is accurate enough for a simulator: the camera and collision checks need the size and silhouette, not the airfoil shape. The 1200 mm span is used in the aerodynamic model. The wing area and mean chord there (0.2455 m² and 0.206 m) are reference values: the coefficients were fitted together with them, so change them only together with the coefficients.

![Heewing T2 Cruza main dimensions, top view](/images/cruza/cruza_dimensions_en.png){: width="1320" height="1144"}

## The pitot tube

![CUAV SKYE 2 pitot tube on the Cruza](/images/cruza/pitot_skye2.jpg){: width="1539" height="860"}

Our Cruza carries a CUAV SKYE 2, an airspeed sensor made for larger UAVs: a pitot tube with a 35 W heater, DroneCAN connection, 6S and higher supply. The heater worked fine: the sensor temperature stayed at 42–44 °C for the whole flight.

In one of the two flights the sensor stopped reporting data several times:
- at 1513.6 s, for 1.8 s (throttle 72%, 9.7 A, 22.1 V);
- at 1588.6 s, for 4.8 s (throttle 100%, 22.6 A, 21.3 V, the lowest voltage of the flight).

The dropouts coincide with high throttle at the end of the flight, when the battery was already discharged. In the other flight almost two minutes were flown above 80% throttle at about 22.7 V, with no dropouts. We haven't found the cause yet: the average voltage in the log is far from the sensor's lower limit (16 V). It may be short voltage dips that the log is too slow to record, or interference from the power system at high throttle. If you've seen this with a SKYE 2, we'd be glad to hear from you.

## How the SITL plane model works

A plane in ArduPilot SITL (SIM_Plane.cpp) is defined by a JSON file with aerodynamic coefficients. Important details:
- **the mass is fixed at 2.0 kg** for every plane, so all forces have to be scaled to that mass;
- **there is no inertia:** a moment becomes angular acceleration directly, so the moment coefficients are effective values, not "true" aerodynamic ones;
- **thrust is linear in throttle:** thrust = 28 N × (PWM − 1000) / 1000, independent of airspeed. The only way to shape the thrust curve is the throttle output limits (SERVO3_MIN/MAX).

## The first version didn't fly

The first version was built from the geometry and typical coefficients. Thrown from 2 m, it hit the ground, and in level flight at 22 m/s it needed twice as much elevator as the real plane. It became clear that the coefficients had to come from flights, not from a handbook.

## How the coefficients were fitted

We used two real flights: 430–1085 s of the first log, 206–545 s and 1312–1595 s of the second, about 22 minutes in total. From the logs we took:
- gyros and accelerometers (IMU, ~50 Hz);
- servo and throttle outputs (RCOU);
- airspeed (ARSP);
- barometer and battery (BARO, BAT).

The data was resampled to 25 Hz and low-pass filtered at 2 Hz. Two corrections to the raw data:
- the flight controller is mounted at −1.5° to the thrust axis;
- the barometer inside the fuselage reads higher as airspeed grows; correction h − 0.025·V².

Then step by step.

1. **Thrust and drag from the accelerometer.** Longitudinal acceleration = (thrust − drag) / mass. Real thrust scaled to 2.0 kg: ~1 N at 28% throttle, 4.5 N at 50%, 8 N at 70%, 12.9 N at 95%. Real thrust grows faster than linear, so we took the straight line that fits the whole flight best: SERVO3_MIN 906, SERVO3_MAX 1451. At cruise throttle (50–80%) the error is up to 0.6 N.
2. **Trim from the elevator in level flight.** Elevator position versus airspeed at 16–32 m/s gives two ratios: c_m_0 / c_m_δe = 0.080 and c_m_α / c_m_δe = −1.75. The elevator is neutral at 19–20 m/s.
3. **Dynamics from the gyro responses to control inputs.** The model is run with the same control deflections as in the log, and the coefficients are adjusted until the angular rates match. Roll: c_l_p = −4.52, c_l_δa = 0.282. Yaw: c_n_r = −2.87, c_n_δr = 0.101.

An honest limitation: data like this pins down the ratios of the coefficients well, but their absolute values less so. For pitch we took c_m_δe = 0.348 and c_m_q = −64.9; with these the elevator responses look like the real ones.

## Results

Takeoff was the priority: after the throw the model must not sag more than a meter, and then it must climb confidently.

![Hand launch: model before and after the fit against the real flight](/images/cruza/n1_launch_en.png){: width="1320" height="506"}

| Test | Model before fit | Model after fit |
|---|---|---|
| AUTO takeoff (throttle 80%, pitch 15°): sag | 1.9 m | 0.15 m |
| AUTO takeoff: height after 8 s | 11 m | 28 m |
| FBWA, full throttle, stick back: sag | 0 | 0 |
| FBWA, full throttle: height after 8 s | 26 m | 54 m |

Real throws for comparison (with the barometer correction): +34 m in 8 s in the first flight; in the second, a 0.7 m sag, then +15 m in 8 s.

![Elevator in level flight: model vs real plane](/images/cruza/n2_trim_en.png){: width="935" height="495"}

Elevator in level flight: the fitted model passes through the real plane's points, with the elevator neutral at 19–20 m/s.

![Thrust versus throttle: SITL vs real plane](/images/cruza/n3_thrust_en.png){: width="935" height="495"}

Thrust versus throttle: the SITL straight line against the real plane's thrust computed from the accelerometer.

![Throttle for level flight: model vs real plane](/images/cruza/n4_level_en.png){: width="935" height="495"}

Throttle for level flight: at 21–27 m/s the model needs about 5% less throttle than the real plane; at 29–33 m/s they match.

![Roll and pitch stick steps in FBWA: model vs real plane](/images/cruza/n5_steps_en.png){: width="1210" height="660"}

Stick steps in FBWA: on a 45° roll step the model reaches ~40° in about 1 s. On a 25° pitch step it reaches 23–24°, with a slow ±5° oscillation remaining. The glide at low throttle is steeper than in reality: at idle SITL produces negative thrust.

## Hand launch

The throw is done by a Lua script, cruza_launch.lua: [full text and installation](/posts/hand-launch-ardupilot-sitl-lua.html). In AUTO it fires right after ARM; in other modes, once the throttle is above half. The script puts the plane 2 m above the launch point:
- nose up 15°;
- airspeed 15 m/s, directed 5° upward, which gives an angle of attack of about 10°.

The pilot throws the plane mostly forward, for horizontal speed, not upward. The 15 m/s is the throw plus the slipstream of the two propellers: SITL thrust does not increase at low airspeed, and from a real throw of ~10 m/s the model would sag about five meters. The script uses the `sim:set_pose` function.

## Files

**cruza_t2.json**, in full:

```json
{
  "s": 0.2455, "b": 1.2, "c": 0.206,
  "c_lift_0": 0.15837, "c_lift_deltae": 0.0, "c_lift_a": 3.7199, "c_lift_q": 0.0,
  "mcoeff": 50.0, "oswald": 0.5584, "alpha_stall": 0.25916,
  "c_drag_q": 0.0, "c_drag_deltae": 0.0, "c_drag_p": 0.07032,
  "c_y_0": 0.0, "c_y_p": 0.0, "c_y_r": 0.0, "c_y_deltaa": 0.0,
  "c_l_0": 0.0, "c_l_deltar": 0.0, "c_n_0": 0.0, "c_n_deltaa": 0.0,
  "deltaa_max": 0.3491, "deltae_max": 0.3491, "deltar_max": 0.3491,
  "c_l_p": -4.52304, "c_l_deltaa": 0.28188, "c_l_r": 0.0,
  "c_m_a": -0.61058, "c_m_q": -64.8857,
  "c_n_b": 0.1832, "c_n_r": -2.86966, "c_n_p": 0.04702,
  "c_y_b": -0.27715, "c_l_b": -0.31859,
  "c_n_deltar": 0.10128, "c_y_deltar": -0.07919,
  "CGOffset": [0.0, 0.0, 0.0],
  "c_m_0": 0.02792, "c_m_deltae": 0.34811
}
```

**cruza_t2.parm**, the key lines (the rest are controllers, TECS, takeoff and navigation from the real plane's parameter dump):

```
AIRSPEED_MIN     9
AIRSPEED_CRUISE  15
AIRSPEED_MAX     30
TRIM_THROTTLE    45
SERVO3_MIN       906     # thrust fitted to the logs
SERVO3_MAX       1451
SERVO3_TRIM      906
SERVO1_FUNCTION  4       # ailerons
SERVO2_FUNCTION  19      # elevator
SERVO4_FUNCTION  21      # rudder
SCR_ENABLE       1       # launch script
AHRS_EKF_TYPE    10      # AHRS uses the simulator state (needed for the throw)
EK3_ENABLE       0
BATT_CAPACITY    21000   # 6S 8000 mAh × 2.62: the SITL current formula overstates current
```

**cruza_launch.lua**: put it in the scripts folder where you start SITL.

Launch:

```
sim_vehicle.py -v ArduPlane --model plane:cruza_t2.json --add-param-file=cruza_t2.parm -w
```

Tested on ArduPlane 4.8.0-dev and on master as of 15.12.2026.

## Next steps

- Fly the model in Mission Analyzer and compare how it feels against the real plane.
- Refine pitch and low throttle with new flights, especially elevator steps.
- Find the cause of the pitot tube dropouts.

The files and charts are in the repository. Feedback from Cruza pilots is very welcome.

(c) Serhii Horbachevskyi, s.gorbi@gmail.com
