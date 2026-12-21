---
title: "The simulator log: the developer's main tool"
description: "Why one simulator log is the main tool for finding bugs in a UAV simulator: sources, line format, real cases and log hygiene."
date: 2026-12-19
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions/25
---

When one person builds a simulator and several people fly it, the main question is how to find out what went wrong. A pilot says "it was laggy", "there is a house standing on water", "the truck wasn't drawn". Behind words like these there can be a dozen different causes. A flight cannot be repeated exactly, and guessing means fixing the wrong thing.

That is why Mission Analyzer has kept a log from the very beginning: `sim_commands.log`, next to the program. It is not a task manager yet — nothing assigns or schedules work by itself. But it already is task management: the program records what happened, and the developer reads the records, finds the cause and decides what to do. A flight is a test session, and the log is its report.

![Where the log comes from: seven sources write into one file; the pilot sends it, the developer finds the cause, and the next flight checks the fix](/images/log_flow.png){: width="1600" height="900"}

*Where the log comes from: seven sources write into one file; the pilot sends it, the developer finds the cause, and the next flight checks the fix.*

## One log

There used to be several logs: separate ones for the simulation, for map downloads, for collisions. In practice we only ever read one; the rest just piled up. Now there is one log for reading. Everything that matters to a person is in `sim_commands.log`, and next to it there are only service files:
- the output of the SITL autopilot itself;
- the tlog telemetry — optional, as on a real aircraft;
- thread stacks in case the camera process crashes: a crashed process can no longer write anything to the common log.

The log keeps one day: on every start the program trims entries older than 24 hours. You flew, you sent it, we sorted it out — after that it is no longer needed.

## How to read a line

Every line is a time, a section tag and a fact:

```
16:11:05  [аудит] зависань вікна 11, разом 11.0 с, найдовше 1.6 с
16:12:40  [удар] з чим: RAIL CATENARY 201 m AMSL; борт 198 м AMSL, 50.458694 30.421352
16:12:40  [удар] чорна скринька: …
16:20:13  [Фура] модель з частин: tractor.glb, trailer.glb (…\Transport\Truck)
18:52:07  [далекомір] точка 50.529850, 30.796020, 121.0 м AMSL; дальність 312 м від борту
```

The tags let you slice the log: find all collisions, all starts, everything about the camera. The text is in Ukrainian, like the program's own language — the log is read by a person. (In order: window stalls; collision with the rail catenary wires; the collision verdict; the truck model built from parts; a rangefinder point.)

## What it has already helped to find

A few cases from the last few days:
- **"It was a bit laggy."** The log showed that the camera on the graphics card kept rendering 28 frames per second, but only 1–4 reached the screen: it was the program window that froze, not the camera. The cause turned out to be outside the program — an archiver was running at the same time. Without the log we would have been looking for a bug in the camera.
- **"Only the tractor of the truck is drawn."** The log said "own model Transport/Truck: 6.46 x 3.06 x 3.95" — a folder had been selected, and the program took a single file from it. Found in a minute from one line.
- **"The electric train wasn't drawn."** The line "no model file …\Transportr\Train\…" — a typo in the folder name.
- **A collision with the wires above the rails.** "[удар] з чим: RAIL CATENARY" told us at once what the aircraft hit, and the check went straight to the overhead line rather than to the terrain.

In every case the cause was found without flying again.

## The rangefinder: a task straight from the flight

Visual mistakes are the hardest to describe: "somewhere in Brovary a house was standing on water". To find such a place we used to reconstruct the flight track and guess. Now the program has a rangefinder. Pause, press L, click the problem spot — and the log gets the point's coordinates and everything that lies there according to the program's data: a building with its area and source, water, a road, a bridge, obstacles. In effect, the pilot hands the developer a task right from the cockpit, with an exact address.

## Log hygiene

A log is useful only while it can be read. After a day of flying ours had grown to 6,000 lines and 1.5 MB, and a third of them were repeats of a single service line. We went through it and kept only what we actually use. The log became 60% smaller. The principles we arrived at:
1. **Record facts, not guesses.** "Not drawn: no file X" is better than "something is wrong with the model".
2. **Record on change, not on every tick.** A state that has not changed does not need repeating every 10 seconds.
3. **Delete debug lines once the question is closed.** They are needed during an investigation; after that they become noise.
4. **The log must not slow the simulator down.** Lines are written by a background thread: a busy disk used to freeze the window for up to two seconds per line.
5. **One log for people.** Everything needed for an investigation is in one file that is easy to send.

## How to send the log

If something went wrong, send `sim_commands.log` from the program folder to s.gorbi@gmail.com and write a couple of words about what you saw and roughly when. The log contains the coordinates of your flights, so send it by e-mail rather than in a public comment.

(c) Serhii Horbachevskyi, s.gorbi@gmail.com
