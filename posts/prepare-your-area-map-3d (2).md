---
title: "How to prepare your own area for the UAV simulator: map, ground and 3D landmarks"
description: "How to prepare your own area for flights in the Mission Analyzer UAV simulator: what one button does, why imagery alignment and the ground model matter, how to add your own 3D model."
date: 2026-12-19
updated: 2027-01-01
image: /images/prepare-area/terminal_own_model.jpg
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions/24
---

To fly over your own town in Mission Analyzer, you only need to select an area and press one button. After that the program works by itself, sometimes for a long time. This article explains where that time goes and why it is needed. The second part shows how to put your own 3D model on the map: a railway station, a church or a factory that helps you recognise the terrain.

## Why prepare the area in advance

When you simulate a flight on a computer, the internet may be slow or missing altogether. So the program stores on disk everything the camera sees and everything you can collide with. An area is prepared once, and you can fly in it as often as you like.

There is a second reason. The map data comes from different sources, and they do not agree with each other. A road was traced over one satellite image, a building was found in another, and the height of the ground was measured by a radar in space. If you simply lay all of this on top of each other, the road will run through the forest and a hill will grow in the middle of a street. Preparation is what turns a set of files into terrain.

## One button

Open the **Map** tab. There are two ways to go:

- **Prepare for mission**: the program takes the route of the loaded mission and 8 km on each side of it;
- **Prepare area**: first select the place you need on the map with the right mouse button.

Before it starts, the program shows how long the work will take. The first estimate is rough; later the program knows the speed of your computer and your connection and predicts more accurately. You can stop at any time with the **Cancel** button: everything that is already done stays.

A green square means everything there is ready. A red one means something is missing. You can still fly over a red square, but the ground will be rougher. After a program update, finished squares may turn red again: the calculation rules have changed, and the ground has to be recalculated. What has already been downloaded is not downloaded again.

**Tip:** start with a small area around your route. There will be time to prepare the whole region later, and you will want to make the first flight today.

You don't need the **Details** view for this. Its **Download layer for area** button takes only the one selected layer, not everything that is missing.

## What happens after you press it

| Step | What the program does | What it gives you in flight |
|---|---|---|
| 1. Terrain | downloads ground heights | hills and ravines where they should be |
| 2. Forest and fields | downloads tree heights and the type of surface | the forest has height, and the thermal camera tells a field from water |
| 3. Roads, water and buildings | downloads roads, railways, rivers, buildings, power lines, masts | the landmarks you navigate by |
| 4. Checking roads against the image | checks whether the roads lie where the satellite image shows them | the road lies on the road |
| 5. Ground surface | combines all of this into a single ground model and builds the bridges | level roads, water without humps, bridges at their proper height |

The first four steps need the internet; the last two load the computer. The longest is usually the fourth: the check needs detailed imagery, and in a city that is about two hundred megabytes per square. So a city with its suburbs is prepared fairly quickly, while a whole region can take several hours.

## Checking against the image: why roads should not be moved without proof

People traced the roads on the map over one set of images, and the simulator camera shows another. So a road may end up lying next to itself. Here is a real place east of Brovary, near Kyiv, where the data is shifted by almost 10 metres:

![Simulator camera: the drawn road runs beside the real one, through the yards](/images/prepare-area/road_before_alignment.jpg){: width="1280" height="720"}
*This is how the road lies in the data: the asphalt is drawn next to the real street*

![The same place: the road lies where it should on the image](/images/prepare-area/road_after_alignment.jpg){: width="1280" height="720"}
*The same road after the check*

The first idea that comes to mind is to let the program move all the roads to match the image. That is what we did, and then we measured the result and were surprised. Around Kyiv the roads in the data usually lie correctly, within 1–2 metres, but in places the program was moving them 7–9 metres from the right position onto the roadside.

Shadows seem to be to blame. Buildings shade one side of the street, and the program took only the sunlit part for the road. On top of that, an error in one section spread to the next.

The rule is different now: **a road is left alone until it is proven to be in the wrong place**. The program takes cross-sections of the image along every major road and looks for where the asphalt really is. It accepts a shift only if:

- the error is at least 7 metres;
- two independent halves of the roads show the same shift;
- roads in the neighbouring sections confirm it;
- after the shift the roads really do fit the image better than before.

Under this rule not a single section moved in Kyiv, while the area near Brovary fell into place. Bridges over water are fitted separately: there is flat water around a bridge, and nothing there to confuse it with.

Buildings are not moved to match the image. Instead the program removes false ones: the neural network that looked for them in satellite images sometimes finds a "building" in the middle of a highway, on railway tracks or on water.

## The ground model: why a hill grows in the middle of a city

SRTM heights were measured by a radar in space. The radar cannot tell the ground from a roof, so a high-rise looks like a hill to it. Here is a real example from the Pechersk district of Kyiv:

![Height profile across Pechersk: SRTM shows a peak 70 metres above the terrain cleaned of buildings](/images/prepare-area/srtm_vs_clean_terrain_en.png){: width="1280" height="620"}
*Two kilometres across Pechersk. A 67-metre building stands next to the peak, and the radar took it for the ground*

Put a building on "ground" like that and it ends up on top of its own roof, while the street climbs uphill. So the program starts from the FABDEM terrain, from which buildings and forest have already been removed. Even that is not enough, because there is only one height point for roughly every 30 metres. The model then needs more work:

- **an airfield** becomes flat, so the aircraft does not bounce on the runway;
- **roads and railways** get a smooth profile along their whole length, without steps;
- **water** lies at one level instead of flowing uphill;
- **bridges** get spans and piers, and you can fly under them;
- **the road before a bridge** is raised on an embankment. The height data does not contain it, and without it a short overpass above railway tracks turned into a hump.

This takes from ten seconds to a minute per square, depending on the computer. The internet is no longer needed. The order matters here: first the check against the image, then the ground. Otherwise the level strip for the road would end up beside the road. That is why, after a new check, the program recalculates the ground in the neighbouring squares.

Why go to all this trouble? Because everything uses this same ground: the camera, the collision check and the ArduPlane autopilot. If the camera shows a field while the autopilot believes there is a hill, training loses its meaning. Here you can only hit what you can see.

## 3D landmarks: when a box is not enough

Once the map is prepared, every building already has volume: a footprint from the data and a height. For most buildings that is enough. But people navigate by exactly the ones that look like nothing else. Here is the terminal of Kyiv (Zhuliany) airport:

![Kyiv airport terminal built from map data: a long box with a red roof](/images/prepare-area/terminal_from_map_data.jpg){: width="1280" height="720"}
*From map data: the footprint is right, but the building looks like a warehouse*

![The same terminal as its own 3D model: a glass facade and arched roofs of different heights](/images/prepare-area/terminal_own_model.jpg){: width="1280" height="720"}
*Its own 3D model: now there is no mistaking this building*

You don't have to model the whole city. Follow your route in your mind and write down what a navigator would call out: a station, a grain elevator, a church, a chimney, a stadium. Five such buildings will give you more than a hundred ordinary houses. Bridges don't need modelling either: the program builds them itself.

### Step 1. Prepare the model

- **Format:** `.glb`, `.gltf` or `.obj`. FBX and STL are not supported, but they are easy to convert in the free Blender.
- **Accuracy:** outline and height matter more than details. You can't see door handles from 60 metres up.
- **Number of faces:** for a model without textures, preferably up to 60 thousand. The program simplifies a more complex one by itself, and small details may merge. Blender has the Decimate modifier for this.
- **Size:** build the model in metres, and there will be less room for error.

### Step 2. Put it in a folder

Each model lives in its own subfolder of `models3d`, next to the program. Put everything the export produced there, including the `.mtl` file and the textures. The program finds the main file by itself.

### Step 3. Put it in place

Open the **Configuration** page, find the “3D objects on the scene” block and fill in:

- **coordinates** of the centre of the base. They are easy to copy from Google Maps: right-click the building, and the coordinates are in the first line;
- **azimuth**: where the front of the model faces. 0 is north, 90 is east;
- **units**: metres, centimetres or millimetres.

This is a handy way to add what is not on the map: a mast, a vehicle, a new building. If the map data already has a building in that spot, it will be drawn too, and the model will overlap with it. So buildings in Kyiv are better added as landmarks: the **Map** tab, the **3D models** button, the **Kyiv** section, **Add**. Under a landmark, the box from the map disappears.

### Step 4. Check before you fly

Below the form there are two thumbnails: a side view and a top view. A red arrow shows the front. The dimensions in metres are written next to them. These are the most common mistakes:

| What you see | Cause |
|---|---|
| Height is 0.1 m instead of 100 m | wrong units |
| The model is lying on its side | for OBJ, choose the other up axis: Y or Z |
| The facade faces the wrong way | correct the azimuth |
| In flight, the roof from the satellite image shows from under the model | move the coordinates a few metres in that direction |

The model stands on the same ground model, and hitting it counts just like hitting a real building. So prepare the map first and place buildings afterwards.

## What works in other countries

Terrain, forest, roads, buildings, water and bridges are available for most countries and are prepared in the same way. The quality depends on how well the area is mapped in OpenStreetMap. The catalogs of checked airfields, TV towers and petrol stations, however, so far cover mostly Ukraine, and the 3D landmarks cover Kyiv. There is [a separate article](/posts/uav-simulator-landmark-catalogs.html) about them.

## Found a mistake? Mark it right in flight

Pause the simulation, press **L** (rangefinder) and click the problem spot in the camera view. The coordinates of the point, and what is there according to the program's data, go to the `sim_commands.log` file. Send it to us: that is enough to find the cause.

And if you have made a model of a building in your town, show it in the [GitHub discussions](https://github.com/Mission-analyzer/Mission-analyzer-python/discussions). We would love to see what you fly over.
