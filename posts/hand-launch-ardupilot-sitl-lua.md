---
title: "Hand launch of a plane in ArduPilot SITL: a Lua script"
description: "A Lua script that hand-launches a fixed-wing plane in ArduPlane SITL, shown on the Heewing T2 Cruza: how it works, installation, parameters and how to adapt it to another aircraft."
date: 2026-12-22
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions/23
---

The Heewing T2 Cruza takes off from the hand, but in the ArduPilot simulator (SITL) the plane sits on the ground. This script does the throw for you.

## The aircraft

The Heewing T2 Cruza is a twin-motor foam (EPP) plane. The manufacturer recommends a takeoff weight of 1.5–2.5 kg and a 6S battery; the propellers are 8-inch.

![Heewing T2 Cruza main dimensions, top view](/images/cruza/cruza_dimensions_en.png){: width="1320" height="1144"}

## How it works

- In AUTO the plane is thrown right after ARM.
- In other modes it is thrown once the throttle is above half.
- There is one throw per arming. After DISARM you can throw again.

The script puts the plane 2 m above the launch point, nose 15° up, moving at 15 m/s along its heading. From there the autopilot flies: in AUTO with no wind the model is at about 30 m after 8 seconds.

![Hand launch, side view: the moment of the throw and the first 8 seconds in AUTO](/images/cruza/hand_launch_side_view_en.png){: width="1320" height="1034"}

## Installation

1. Save the script from the end of this page as `cruza_launch.lua` in the `scripts` folder where you start SITL.
2. Set the parameters:

   ```
   SCR_ENABLE        1
   AHRS_EKF_TYPE     10   # position comes straight from the simulator
   EK3_ENABLE        0
   TKOFF_THR_MINACC  0    # do not wait for the push
   ```

3. Restart SITL. The message "Cruza: hand launch ready" appears.

## For another aircraft

Remove the `is_cruza()` check from `update()` and adjust the numbers at the top of the script:

| Setting | Cruza | Meaning |
|---|---|---|
| `THROW_SPEED` | 15 m/s | throw speed |
| `THROW_HEIGHT` | 2 m | height above the launch point |
| `THROW_PITCH` | 15° | nose above the horizon |
| `THROW_PATH` | 5° | direction of flight above the horizon |

If the plane sinks to the ground after the throw, increase `THROW_SPEED`.

## Important

The script is for the simulator only. The plane appears already flying and the accelerometer feels no push, which is why `TKOFF_THR_MINACC` is 0 here. Don't leave it at 0 on a real plane: the [ArduPilot documentation](https://ardupilot.org/plane/docs/automatic-takeoff.html) suggests about 15 m/s² for most aircraft.

## The script

```lua
--[[
  cruza_launch.lua -- hand launch of the Heewing T2 Cruza in ArduPlane SITL (Mission Analyzer).

  When: in AUTO, right after ARM; in other modes (FBWA, MANUAL...), after ARM once the throttle is above half,
  as in real life: throttle up, then throw. One throw per arming.

  What: puts the aircraft 2 m above the launch point, nose 15 degrees up, moving at 15 m/s along the heading and
  5 degrees upward. The path is below the nose, as in a real throw: the angle of attack is about 10 degrees and the
  wing carries the aircraft at once.
  15 m/s is the throw plus the slipstream of the two propellers.
  Needs AHRS_EKF_TYPE = 10. Simulator only: sim:set_pose does not exist on a real flight controller.
--]]

local MODE_AUTO = 10
local K_THROTTLE = 70          -- SRV_Channel::k_throttle
local THROW_SPEED = 15.0       -- m/s
local THROW_HEIGHT = 2.0       -- m above the launch point
local THROW_PITCH = 15.0       -- degrees: nose above the horizon
local THROW_PATH = 5.0         -- degrees: direction of flight above the horizon

local thrown = false

-- Works only with the Cruza model: conventional tail, elevator on channel 2 (SERVO2_FUNCTION = 19).
-- For another aircraft remove this check.
local function is_cruza()
    return param:get('SERVO2_FUNCTION') == 19
end

local function throw()
    local loc = ahrs:get_location()
    if not loc then
        return false
    end
    local yaw = ahrs:get_yaw()
    loc:alt(loc:alt() + math.floor(THROW_HEIGHT * 100))

    local quat = Quaternion()
    quat:from_euler(0, math.rad(THROW_PITCH), yaw)

    local vel = Vector3f()                              -- earth frame: north, east, down
    local cp = math.cos(math.rad(THROW_PATH))
    vel:x(THROW_SPEED * cp * math.cos(yaw))
    vel:y(THROW_SPEED * cp * math.sin(yaw))
    vel:z(-THROW_SPEED * math.sin(math.rad(THROW_PATH)))

    sim:set_pose(0, loc, quat, vel, Vector3f())
    gcs:send_text(6, "Cruza: hand launch")
    return true
end

local function update()
    if not is_cruza() then
        return update, 1000
    end
    if not arming:is_armed() then
        thrown = false
        return update, 50
    end
    if thrown then
        return update, 200
    end
    local thr = SRV_Channels:get_output_scaled(K_THROTTLE) or 0
    if vehicle:get_mode() == MODE_AUTO or thr > 50 then
        thrown = throw()
    end
    return update, 50
end

gcs:send_text(6, "Cruza: hand launch ready")
return update, 1000
```

Tested on ArduPlane 4.8.0-dev. The Cruza model for SITL is here: [Heewing T2 Cruza in ArduPilot SITL: a model fitted to real flights](/posts/heewing-t2-cruza-ardupilot-sitl.html).

(c) Serhii Horbachevskyi, s.gorbi@gmail.com
