# AddTurn GPX

Česká verze je zde: [README-CZ.md](README-CZ.md)

Application: <https://dushino.github.io/addturngpx/>

AddTurn GPX is an editor of routes for navigation. It adds turn instructions and points of interest to a route, by hand or automatically at real junctions, and saves the result for your watch or another GPS device. It runs entirely in your browser, with no server and no account. Only the optional route planner needs a free GraphHopper account.

It works with three kinds of files:

| Files | What the app does | How to save |
| --- | --- | --- |
| **GPX from any source** | Opens routes and tracks from route planners, GPS devices or race websites. You can edit the route line and the waypoints, snap a recording to roads, generate turns and reverse the route. | **File → Save**: a standard GPX 1.1 file, see [General GPX files](#general-gpx-files) |
| **FIT** (Garmin) | Opens courses and recorded activities. Exports any open route as a course with turn instructions for Garmin watches. | **File → Export FIT**, see [Garmin watches and FIT files](#garmin-watches-and-fit-files) |
| **GPX for Suunto** | Adjusts any open route to Suunto's strict rules, so that the Suunto app imports its turns and points of interest. | **File → Save**: the same GPX file, no setting needed, see [Suunto watches](#suunto-watches) |

You can open one kind and save another, for example make a Garmin course from the GPX file of a race, or a GPX file from a FIT activity.

![AddTurn GPX with a route and generated turn instructions](docs/img/overview.jpg)

*A route with the turns added by **Route → Generate turns**: their icons on the map, in the panel the list of waypoints with the distance from the start, from the previous turn, the altitude and the coordinates, and under the map the elevation profile with the waypoints.*

**What has been tested on a watch:**

- **Garmin**: a course copied to the watch by USB shows the turns with the right icon and distance. Navigating a whole route hasn't been tried yet.
- **Suunto**: tested only on a Race 2. With firmware 2.56.28 the distance to the next turn is not reliable, so read the [warning](#suunto-watches) first.

## Quick start

1. **Open a route**, a `.gpx` or `.fit` file, with **File → Open** (see [Opening a route](#opening-a-route)), or [plan a new one](#planning-a-new-route).
2. **If the route was recorded** by a watch or a GPS device, choose **Route → Snap to roads** first, so that it runs exactly along the roads and paths of the map.
3. **Add the turns:** choose **Route → Generate turns**; they are added at once (one Undo removes them). Or add turns and points of interest yourself by clicking the route.
4. **Save the route for your device:**
   - **Garmin watch**: **File → Export FIT**, then copy the file to the watch by USB (see [Garmin watches and FIT files](#garmin-watches-and-fit-files)).
   - **Suunto watch**: **Save**, then import the file into the Suunto app (see [Suunto watches](#suunto-watches)).
   - **Another device or app**: **Save**, then open the GPX file there (see [General GPX files](#general-gpx-files)).

> **⚠ Don't navigate the route in reverse.** The instructions are written for the direction of the route. If you choose on the watch to follow the route backwards, they no longer match: a "turn right" becomes a left turn when you come from the other side. To go the other way, use **Route → Reverse route** (see [Reversing the route](#reversing-the-route)) and save the reversed route.

## Opening a route

- **File → Open**: choose a `.gpx` file on your device, or a `.fit` file (a Garmin course or an activity recorded by a watch, see [Opening a FIT file](#opening-a-fit-file)). On a computer you can also drag the file into the window.
- **Share on Android**: in your file manager, select the `.gpx` or `.fit` file and choose *Share* → *AddTurn GPX*. This needs the [installed app](#installing-on-your-phone-and-offline-use). Android's *Open with* list shows only native apps, so AddTurn GPX can't appear there. You can share one file at a time.
- **Open with on a computer**: if you installed the app from Chrome or Edge, right-click a `.gpx` or `.fit` file and choose *Open with* → *AddTurn GPX*. The browser asks for permission the first time.

The app remembers the open file and your unsaved changes, so closing the tab or reloading the page doesn't lose your work.

## Planning a new route

**File → New route** plans a route on the map: you place the points and [GraphHopper](https://www.graphhopper.com) finds the way along real paths between them. You don't need this if you already have the route in a GPX or FIT file.

The route search needs **your own free API key**, which takes a few minutes to get:

1. Create a free account at [graphhopper.com](https://graphhopper.com/dashboard/signup).
2. Open [API Keys](https://graphhopper.com/dashboard/api-keys) in the dashboard and copy your key.
3. Choose **File → New route** in AddTurn GPX and paste the key. The app remembers it in this browser. To change or remove it, open **Settings** (the gear in the toolbar).

Once you have entered the key, the app is ready to plan a route whenever no route is open: when it starts, after **File → Close** and after you discard a planned route. Just click the map. Opening a file ends planning. Without a key, the panel only tells you how to open a file or plan a route.

Then plan the route:

- **Foot** or **Bike** sets the profile. It applies to the next points you add, so one route can combine both.
- **Add a point**: click (or tap) the map. The first point is the start.
- **Change the route on a computer**: drag a point to move it, click it to remove it, or drag the line to add a point in between.
- **Change the route on a phone or tablet**: drag a point with your finger to move it. Or tap it, then tap the map where it should go, or tap **Remove** in the bar at the top. To add a point in between, press and hold the line.
- **Back to start** adds the way back to the first point, to close a loop.
- **Undo** and **Redo** work for all of this. Distance, ascent and descent are shown in the panel. As soon as the first part of the route has been found, the **elevation profile** under the map shows it, with GraphHopper's elevation, and follows every change (see [The screen](#the-screen)). A route in progress survives reloading the page.
- **Finish** creates the route and returns you to normal editing: rename the route, add turns with Generate turns, and save. You can't go back to planning after that.
- **Discard route** (or **File → Close**) drops the planned route and starts again with an empty map. Opening a file drops it too. Once the route has two points or more, the app asks first. A single point goes without asking, so a stray click doesn't get in the way.

Good to know:

- GraphHopper's free plan is for **non-commercial use**, gives 500 credits a day and has a limit per minute. Adding a point usually costs 1 credit, moving one up to 2, and Undo costs nothing. If you hit the per-minute limit, the app waits and continues by itself.
- **On a Suunto watch**, a route planned here hasn't been tested yet (see [Recommended workflow](#recommended-workflow-tested-on-a-watch)).

## The screen

- **Map**: the route with arrows showing the direction of travel, plus the waypoints. The buttons on the left zoom in and out, show your location (while the location is being found, a blue circle spins in the icon – click it to cancel; then the icon turns blue, and another click hides the location; if the location can't be found, the icon turns red and crossed out, the reason is in its tooltip and a message, and the next click tries again), and **⤢ Fit route** shows the whole route, also while you are planning one. The **pin** button below them (or **Ctrl+G**) is **Go to**: type coordinates – decimal like `45.7661, 6.8385` (also `45.7661N, 6.8385E`), or degrees, minutes and seconds like `45°45'58"N 6°50'18"E` or `N 45° 45.966' E 6° 50.309'` – or a distance along the open route in km, as shown in the waypoint list (`67.28` or `67.28 km`). The map zooms in on the place and marks it with a ring until you click the map or press Esc; a waypoint within 5 m of it is selected. The layers button on the right switches between **OpenStreetMap**, **OpenTopoMap** (topographic map with contour lines) and **Satellite (Esri)**. A metric scale bar is in the bottom left corner (above the map credits when they are too long to fit beside it, e.g. on a phone after Generate turns).
- **Panel** (on the right on a computer, a pull-up sheet at the bottom on a phone): file details, the **route name** that your watch will show (you can edit it at any time; Undo works as for other changes), and the list of waypoints in the order you'll reach them on the route. Under each waypoint: the distance from the start along the route, from the previous turn, from the previous waypoint that is not a turn (point of interest, Crossroads, plain waypoint; *---* when there is none) and the altitude, and below that its **coordinates** (latitude, longitude, e.g. `48.957771, 17.209697`) – the same text you can type into **Go to**. A waypoint off the route shows only its altitude and coordinates.
- **Elevation profile** (under the map; on a phone above the collapsed panel, which covers it when you pull it up): the distance from the start along the route on the horizontal axis (in km, the same distances as in the waypoint list) and the altitude of the route points on the vertical one. The axis always spans at least 100 m, so a flat route doesn't look like mountains. Above the chart: the total ascent and descent (a rise or drop smaller than 3 m is not counted, so the noise of a recorded track doesn't add up; the route planner and Export FIT count it the same way) and the lowest and highest point. The area under the curve is coloured by how steep the route is, uphill or downhill alike, and the colour changes smoothly: blue on the flat, then teal (3 %), green (6 %), yellow (10 %) and red at 20 % and steeper. On a long route the colour shows the average steepness over a few pixels of the chart, so it doesn't break up into stripes; zoom in to see every slope. Move the mouse over the chart to see the distance from the start, the altitude and the grade (over 50 m before and after) at that point, and a green dot at the same place on the map. A click (or a tap) keeps the place marked and moves the map onto it; a click on the map or Esc removes the mark. On a phone, drag your finger along the chart. Moving the mouse over the route on the map works the other way round: within a few pixels of the line the profile shows that place. **To zoom in on a part of the route**, drag the mouse across the chart (on a phone, spread two fingers on it): the profile then shows only that part, with its own altitude scale, and the map zooms onto it; the magnifier button above the chart (next to ✕), or a double-click on the chart, shows the whole route again. **Drag the header of the profile** (the line at its top) up or down to change its height; the app remembers it, separately for a computer and a phone, and a double-click on the header returns the usual height. Every waypoint on the route is a small icon on the curve, in its colour from the map (the turn symbol is not rotated, so it shows the instruction itself; generated *Crossroads* are left out); the selected waypoint is larger with a blue ring, and a click on an icon selects the waypoint like the ↓ / ↑ keys (the map moves onto it). **Route → Elevation profile** or **✕** hides it and shows it again; the app remembers your choice. A route without elevation data has no profile. While you plan a new route, the profile shows the planned route (the ascent and descent are the same as in the planner's panel). On a phone turned sideways there is no room for it.
- **Toolbar**: the menus **File** (New route, Open, Save, Save as…, Export FIT, Close) and **Route** (Snap to roads, Generate turns, Edit route, Reverse route, Elevation profile), then Undo, Redo, Save, Settings, and the button that shows or hides the panel. Menu items that can't be used at the moment (for example Route without an open route) are greyed out; *Save as…* is shown only in browsers that can choose where to save (Chrome and Edge on a computer). On a phone the buttons other than the menus show only icons. The app name (or icon) on the left opens this project page on GitHub.

<img src="docs/img/mobile.jpg" alt="AddTurn GPX on a phone" width="260">

While the app is working, the mouse pointer shows an hourglass: while a file is being opened, and while Generate turns or Snap to roads computes (on a long route it takes a moment); with a small hourglass next to the arrow while it waits for data from the internet (downloading road data for Generate turns and Snap to roads, route planning, Follow roads), when you can still move the map.

The layout adapts to the screen (computer, tablet, phone), and the controls follow your system's light or dark mode. The map itself always stays light.

## Colours and icons

| Marker | Meaning |
| --- | --- |
| Orange circle with an arrow | Turn instruction. The arrow is rotated to match the direction you arrive from, so "turn right" points right as you'll see it on the ground. |
| Orange circle with a ring and number | Roundabout, the number is the exit |
| Blue circle with a symbol | Point of interest – water & sea (water, water point, river, lake, waterfall, beach, …) |
| Green circle with a symbol | Point of interest – nature, terrain & wildlife (forest, peak, cave, mushrooms, game, fishing spot, …) |
| Brown circle with a symbol | Point of interest – food & lodging (café, restaurant, hotel, camp, campfire, …) |
| Turquoise circle with a symbol | Point of interest – orientation & transport (info, sight, parking, road, trail, crossroads, geocache) |
| Red circle with a symbol | Safety: danger, avalanche, emergency, aid station |
| Purple circle with a pin | Plain waypoint (no type, or a type the app doesn't know) |
| Green **▶** / red **flag** | *Begin* and *End* – the start and end of the route. Shown but not editable. |
| Grey with a red outline and a red **!** | **The waypoint is not on a route point, so Suunto ignores it and Export FIT leaves it out** – even when it looks as if it were on the route line. The list shows in red how far it is from the route, the panel says how many such waypoints there are, and the editor has a *Snap to the route* button, which moves it to the nearest place on the route line (adding a route point there if needed). Waypoints close to the route are moved onto it when the file is opened (see [What happens when you open a file](#what-happens-when-you-open-a-file)). |
| Red route line | A part of the route that **Snap to roads** couldn't put on a road or path of the map (see *Snapping a recorded route to roads*). |
| Blue ring, slightly larger | The selected waypoint (it keeps the colour of its type) |
| Small, slightly faded turquoise circle | A *Crossroads* waypoint made by **Generate turns** (see *Automatic turn instructions*). It lies below the other markers. |
| Small turquoise badge on a turn | The generated *Crossroads* waypoint lies at the same place as this turn (*Crossroads in advance* 0 m). You can select it in the list. |
| Dark grey circle with a number | Several waypoints at the same place (for example a turn and a water point, or two passes of an out-and-back). The number tells how many. Click it to unfold them (see below). |

**Several waypoints at one place.** They are shown as a dark circle with their count, with small icons of the waypoints around it, placed the same way as the panels described below. Click the dark circle and lines lead from the place to small panels with the icon of each waypoint: two make a V (1 on the left, 2 on the right), three or more a circle with 1 at the top, going clockwise in the order along the route. The circle grows when more waypoints don't fit. Where the route passes the place more than once, each panel also shows the number of the pass. Click a panel to edit its waypoint, or drag it to move the waypoint. Choosing one of the waypoints in the list unfolds the place by itself. A click elsewhere on the map, Esc, closing the editor or choosing another waypoint folds it again. **Begin and End** join the place too, for example on a loop route (or after *Back to start*), where they lie at the same point: their small icons (green ▶, red flag) show that the route starts and ends there. Begin and End can be selected in the panels, but not moved.

The app uses Suunto's 78 waypoint types, and each has its own icon. Export FIT turns them into the closest Garmin types. In the editor, points of interest are listed under the same groups. Other warnings in the list:

- **Unknown type**: the app and Suunto treat the waypoint as a plain *Waypoint*.
- **Several tracks or routes in one file**: Suunto imports each one as a separate route.

## Editing the route

**Route → Edit route** lets you change the route line of any open route, including one planned in the app after *Finish*:

- **Computer**: drag a route point to move it, or click it to select it and then click the map where it should go. **Remove** in the bar at the top (or the Delete key) removes the selected point; a click alone never removes anything. Drag the line to add a new point there.
- **Phone or tablet**: drag a route point with your finger, or tap it and then tap the map where it should go. **Remove** in the bar at the top removes the selected point. Long-press the line to add a point on it; it is selected, so you can tap the map to move it.
- **Follow roads** (on by default) finds the route on roads with GraphHopper, using your API key (see [Planning a new route](#planning-a-new-route)) and the **Foot** / **Bike** profile. Moving, adding or removing a point re-plans the route from the previous waypoint to the next one (turns, points of interest, Begin, End), at most 500 m each way; the rest of the route stays as it is. Points you have moved or added in Edit route, and the points you clicked when planning the route in the app, are **fixed points** (filled on the map): re-planning stops at them like at a waypoint, so a later change nearby doesn't undo your earlier one. They are kept with the open file in this browser (not in the GPX). Each change costs about 1 credit. Turns on the edited point are removed; points of interest on it snap to the nearest point of the new route (up to 50 m away, otherwise they are removed). The app tells you what happened.
- With **Follow roads** off the line goes straight between the points (useful for a path that isn't in OpenStreetMap). Waypoints on a moved point move with it (waypoints have to lie on a route point), and a removed point takes its waypoints with it. A moved point keeps its elevation.
- Begin and End stay on the first and last point.
- Turns elsewhere are not updated. When you have finished, press **Generate turns** again.
- **Done** (or Esc) ends editing. Every change is one Undo step.

### Reversing the route

**Route → Reverse route** turns the route round, for example to run a loop the other way:

- The route points go in the opposite order; Begin and End move to the new ends. Points of interest stay where they are, also at a place the route passes more than once (the first pass becomes the last).
- If the route has turns (generated or added by hand) or generated *Crossroads* waypoints, they are generated again for the new direction, as with **Generate turns**. The road data are already stored, so usually nothing is downloaded. If they can't be loaded (no internet and nothing stored), the route is not reversed.
- The route name gets ` reversed` at the end (*Vracov 5km* → *Vracov 5km reversed*); reversing it again removes it, but only when the name ends exactly like that.
- **Save** then writes a new file (named after the route), so the original file is not overwritten.
- Undo reverts the whole reversal, turns included, in one step.

## Editing waypoints

![Editing a waypoint](docs/img/editor.jpg)

- **Add**: click (or tap) the route line where there is no waypoint yet. The new waypoint snaps to the nearest route point and its editor opens.
  - If there is no route point near the place you clicked (a long straight section), the app adds a new route point exactly on the line. The shape of the route doesn't change.
  - The type is suggested by the same rules as Generate turns: from the junction shape when the road data for the route are stored in the browser, otherwise from the angle of the route only. Where no instruction is needed, *Straight on* is suggested. If a waypoint with a point-of-interest type is selected (for example *Water point*), the new one gets the same type, which makes adding several of them quick.
  - With a mouse, the cursor shows what a click will do: a **crosshair** over the route (adds a waypoint), a **pointing hand** at a waypoint (selects it), and an open hand elsewhere (drag to move the map).
- **Edit**: click a waypoint on the map (or close to it) or in the list to open the editor. Click an empty place of the map, or press Esc, to close the editor.
  - **Type**: turn instructions and roundabouts at the top, points of interest under *Points of interest*. A green dot marks the suggested type.
  - **Name** (optional). Watches may shorten long names. Every new turn gets the text of its instruction as its name, for example *Bear right*, whether you add it by hand or with the generator. When you change the type, this text changes with it. A name you wrote yourself stays.
  - **Delete waypoint**, with a confirmation.
- **Drag** a marker with the mouse (on a computer). It snaps to the route when you drop it.
- **A place the route passes more than once** (an out-and-back route, a spur there and back): when you add or drop a waypoint there, the app asks **which pass** it is for – each button shows the order, the distance from the start and an arrow for the direction of travel, and the map highlights the last 80 m of the route before the place on that pass. The waypoint editor of a waypoint on such a place has a **Pass** row to move it to another pass. Suunto matches a waypoint to the route by its coordinates, so the pass is told by the order of the waypoints in the file; where the order can't tell it (no waypoint between the passes), the waypoint gets its own route point 1 m before the place, on the chosen pass. The shape of the route doesn't change.
- **Undo / Redo**: every change can be undone, including automatic generation as a single step.
- **Modified** next to the file name means the changes haven't been saved to a file yet. The app asks before you close the file or open another one.

## Snapping a recorded route to roads

A route recorded with a GPS device or a watch (for example the official GPX of a race) doesn't lie exactly on the roads and paths of the map: it is a few metres beside them and cuts the corners of junctions. **Generate turns** then misses turns, because it places an instruction only at a junction the route goes through. **Route → Snap to roads** fixes that:

- It downloads the same road and path data from OpenStreetMap as Generate turns (which then doesn't need to download them again) and finds where the whole route runs on the map, not point by point, so the route doesn't jump to a crossing road at a junction or to the next bend of a switchback.
- The snapped parts are replaced by the shape of the roads and paths, through every junction and bend. The elevation is kept from the recording. Waypoints on the route move with their route points.
- Parts farther than **25 m** from any road or path (a path that isn't on the map, or a recording that went astray) stay as they were and are shown **red**. The panel says how long they are. You can fix them by hand in **Edit route**; a part you change turns blue.
- One **Undo** reverts it. If you save the file and snap it again later, the parts already on roads stay as they are and only the parts that still can't be snapped are red.
- **Settings → Snap to roads**: *Snap the route to roads when a file is opened* (off by default) and the maximum distance from a road (25 m by default, 5–50 m).

For a recorded route: open it → Snap to roads → Generate turns → Save.

## Automatic turn instructions

![Generating turn instructions](docs/img/generator.jpg)

**Route → Generate turns** adds turn instructions to the route at once. While the road data are loading, the menu item says *Generating…* and the progress is shown in the file details panel; the result is reported in a short message, and one **Undo** removes it all:

- It downloads the road and path network around the route from **OpenStreetMap** and places instructions **only at junctions the route goes through** – a junction just next to the route (a parallel street, the other side of a square) doesn't count. Neither does a junction a few metres beside the route line on a way that runs alongside the route and moves away from it (a parallel path or pavement drawn right next to the road): a junction counts only if the route passes through it, or follows its ways at the same distance. Each instruction is placed **exactly at its junction**: on the route point there, or on a new route point if the route has none (the shape of the route doesn't change). A bend in the road without a junction gets no instruction. The exception is a **U-turn**: wherever the route goes back the same way (for example at the end of a short dead-end spur, or where an out-and-back route turns), it adds *U-turn*, also in the middle of a road. A short spur like that often comes from a planning point placed just past a junction – if you didn't mean to go there and back, fix the route.
- The network is read from OpenStreetMap **vector map tiles** around the route: first from [OpenFreeMap](https://openfreemap.org), and if that isn't available, from the [OpenStreetMap vector tiles](https://vector.openstreetmap.org). Only if both fail does the app ask the [Overpass API](https://overpass-api.de) data server. The source used is credited in the map's attribution line.
- The instruction depends on the **shape of the junction**, not only on how much the route bends. The angles are taken from the **map**: the direction of the road the route arrives on and the road it leaves on, each measured 5, 10 and 20 m from the junction; the angle is the middle one of the three (so a road that bends only further on doesn't change the instruction). It doesn't matter if the route is drawn a bit off or rounds the corner. Where the route doesn't follow the mapped roads, its own angle is used. Which road the route takes is judged from where the route is 10 and 20 m away; but if that road is more than 3 m from the route 5 m from the junction while another road lies on the route, the route takes that other road – for example when it goes straight on a few metres to the next junction and only turns there, onto a road running beside the first one.
- The directions around the junction are split into **8 sectors of 45°**, measured from straight on: **A** straight on (up to 22.5°), **B / H** slightly left / right (up to 67.5°), **C / G** left / right (up to 112.5°), **D / F** sharply left / right (up to 157.5°), **E** back. The instruction depends on the sector the route leaves into and on the other ways:
  - **A** (straight on): **no instruction** – a way branching off to the side doesn't need one. Only where another way goes straight on too, or leads ahead within the **Narrow fork angle** of the route (a narrow fork), *Keep left / right at fork*, and between such ways on both sides *Straight on*.
  - **B / H** (slightly): another way straight on or slightly to either side (sectors A, B, H) makes it a fork: *Keep left / right at fork* towards the route's side. For example the route bears right and another way goes off more sharply to the right: *Keep left*. If such ways are on both sides of the route, it is the middle one: *Bear left / right* – but when the middle route is also the least bent way, there is no instruction, since you follow it anyway and *Bear left* would point to the outer way on the left. Otherwise no instruction.
  - **C / G** (left / right): *Turn left / right* if another way goes on ahead or to a side (A, B, C, G, H – also the other arm of a T junction). If the other ways only go back, the road just bends: no instruction.
  - **D / F**: always *Sharp left / right*; **E**: *U-turn* when the route goes back along the way it came in on; when it leaves on another way, *Sharp left / right* instead.
  - The other ways are measured at the same distances and taken in the direction farthest from the route, so a way counts as close to the route only if it stays close at all three. Sector limits are softened by 7.5°: another way counts in a sector also up to 7.5° beyond its limit, and a route within 7.5° of a limit that would get no instruction in its own sector is judged in the neighbouring one too.
- Each time it **replaces** the turn, fork and straight-on waypoints (left/right, slight, sharp, U-turn, keep left/right at fork, straight on), including ones added by hand, and calculates them again. Roundabouts, points of interest and start/finish are always kept. Turns that come out the same are not counted as changes, so generating again without a change says the turns are already up to date.
- **Minimum spacing** (default 0 m = no limit) can be set in **Settings** (the gear in the toolbar). Of turns closer together than this, only the more important one is added (forks and straight on first, then the larger angle), and none is added this close to the start or end of the route. Turns at one spot – less than 4 m apart, for example two nodes of one junction – are always merged into one. A waypoint you added (a point of interest) stops a turn within 4 m of it, or within the minimum spacing if that is larger.
- **Two turns closer than 15 m (or the minimum spacing, if larger), to opposite sides** (left and then right, or the other way round), where the route then goes on roughly in its original direction (within 30°): if you could go wrong there – another way goes straight on from the first junction, or one of the two is a fork – **both** turns are added; otherwise it is just a kink in the way and **neither** is added. Other turns closer than the minimum spacing keep only the more important one.
- **A junction right at a U-turn** (the route turns back a few metres past a junction): the way there and the way back are judged separately, and the instructions at the junction are added together with the *U-turn*, even closer than the minimum spacing – for example *U-turn* and 5 m later *Keep left at fork*, where the way back is not the way you came. If the route turns back right in the junction, it depends on the way out: on another way than you came in on it is a sharp turn – one *Sharp left / right* right at the junction, no *U-turn*, however close the two ways are. On the same way it is a *U-turn*, and the way back is judged as if you arrived from the far side of the way you came in on – that way counts as another way, because you could go back along it – with that instruction placed 4 m after the *U-turn*.
- **Turns in advance** (default 0 m, up to 100 m), also in **Settings**: each generated turn is placed this far before its junction, on a new route point, so the watch announces it earlier. The route keeps its shape. The distance is shortened so that the turn never comes before the previous junction (or waypoint) – otherwise you could take the wrong way one junction too early. On an out-and-back route the turn there and the turn back at the same junction then get different points. After changing it, press **Generate turns** again.
- **Narrow fork angle** (in **Settings**, default 25°, 0–45°): where the route goes almost straight on (sector A), another way that leads ahead within this angle of the route makes the junction a narrow fork – *Keep left / right at fork*, even when that way is just beyond sector A (for example the route 13° to the right and a path 34° to the right). A smaller angle gives fewer such instructions, a larger one more; 0 = only ways in sector A count. After changing it, press **Generate turns** again.
- **Add a Crossroads waypoint at every turn** and **Crossroads in advance** (in **Settings**, off and 0 m by default) – an experiment for Suunto watches: after the turns are generated, every turn gets a waypoint of the type *Crossroads* with the same name as the turn, exactly this far back along the route from the turn waypoint (with *Turns in advance* from the moved turn). The idea is that the watch then shows the distance to the next turn in the field for the distance to the next point of interest / waypoint, while turn-by-turn navigation keeps working. Not tested on the watch yet. The two waypoints are in the file in the order along the route: the Crossroads waypoint first; at 0 m both are at the same place and the turn comes first. The Crossroads waypoints are shown in the app smaller than other waypoints and marked *generated* in the list, and the next **Generate turns** replaces them like the turns. Once you change one by hand (name, type or place), it becomes your own waypoint: shown normally and kept by **Generate turns**. Turns you add by hand don't get one. No Crossroads waypoint is added where it would lie 20 m or less along the route after the previous waypoint (a turn, a point of interest, your own Crossroads or the start), or even before it: the watch shows the distance to the turn by itself in the last 20 m, and an extra point there would only get mixed up with the previous one. A Crossroads waypoint, even your own, never stops a turn from being generated.
- **Check of the instruction**: finally each junction is looked at the way someone on the spot sees it – the directions of the ways 5 m from the junction against the way you arrive on (so a road that already bends before the junction counts as bending). If the route is the least bent way, goes on no more than 67.5° to the side, is at least 20° ahead of the next way and all other ways go off by 60° or more, it is simply the way on and **gets no instruction** (a *Turn right* there would point you to another way). If no instruction came out but another way is clearly the one straight on (at least 30° ahead of the next) and the route leaves it, an instruction is **added** by that angle (for example at a roundabout exit). Narrow forks and T junctions keep their instructions.
- Roundabouts can't be detected from the network shape, so add them by hand if you need them.
- Generating needs an internet connection the first time. Loading the map tiles usually takes a second or two. If a source fails, the app tries the next one automatically and shows its progress; the Overpass server is often busy, so it gets up to 3 attempts. If everything fails, the message says why; press **Generate turns** again later.
- Once downloaded, the road data for a route are **stored in your browser for 30 days**, so generating again (also after reopening the app or adding waypoints) doesn't need the server. **Clear road data** in **Settings** deletes them, so the next generation downloads them again – for example when the map has changed. A new version of the app deletes the stored road data, so the next generation downloads them again. Your open route, planned route and settings are kept.

### Why is a turn missing? (Debug turns)

Switch on **Debug turns** in **Settings** (off by default). Selecting a waypoint on the route then shows a **Debug turns** card below its editor, with a picture of the place as Generate turns sees it: north up, a scale bar, the route (blue, with its points and direction), every junction from the road data within 35 m (*J1*, *J2*…) with its ways drawn 5, 10 and 20 m from the junction (grey), the way the route comes in and goes out on (green), the turn angle and the 8 sectors A–H around the junction (purple). Below it, for each junction: how far it is from the route line, the angle of each way from straight on (− left, + right) and its sector, the turn angle from the map and from the route line alone, the instruction and **the rule that decided it**, the **check** of how the junction looks to someone on the spot (see above) and what it changed, and what **Generate turns** did with it – added, or not added because of the minimum spacing (and which turn won), the start or end of the route, a kink in the way, or a waypoint you added nearby (a point of interest within 4 m of a junction, or within the minimum spacing, stops the turn there).

Where a turn is missing, add a waypoint at the place (or select one nearby). **Copy report** copies the analysis as text with coordinates, settings and the directions of all ways, **Download SVG** saves the picture – both handy for a bug report. If the card finds no junction, the map data don't connect the ways there (for example a bridge, or a path drawn only next to the road).

## Saving

**Save** always writes a GPX file, also for a route opened from a FIT file. The same file is meant for Suunto watches and for other apps and devices. For a Garmin watch, use **File → Export FIT** (see [Garmin watches and FIT files](#garmin-watches-and-fit-files)).

- **Save** (Ctrl+S):
  - In Chrome and Edge on a computer, Save overwrites the GPX file you opened.
  - For a route that has no GPX file yet (planned in the app, reversed, or opened from a FIT file), it asks where to save.
  - In other browsers and on phones, the file is downloaded.
- **Save as…** (Ctrl+Shift+S) always asks for a new file.
- When a new file is created (Save as…, or a download), its name is suggested from the route name, for example *Morning loop.gpx*.
- **On a phone**: Save the file, then open it from *Downloads* in the app you navigate with, for example the Suunto app.

## General GPX files

You can open a GPX file from any source: a route planner, a GPS device, a watch or the website of a race. Editing, Snap to roads, Generate turns, Reverse route and Export FIT work the same for all of them.

The saved file is a **standard GPX 1.1 file**, so other apps and devices can read it too. What it contains for Suunto (see [File format](#file-format)) is allowed by the standard. Good to know if you use the file elsewhere:

- **One route.** The file has a single route (`<rte>`), also when you opened a track (`<trk>`) or a file with several routes. An app that reads only tracks won't show it.
- **Turns are waypoints** with a name (*Turn left*) and a type (`Left_turn`). Whether another app announces them as turns, or only shows them as waypoints, depends on that app.
- **Times, heart rate and other recorded data are not kept**, only the route points with their elevation, the waypoints and the route name. If you open a recorded activity, use **Save as…** so that you don't overwrite the original.

### What happens when you open a file

- **A file saved by AddTurn GPX opens unchanged.** Files saved by earlier versions also have an extra *Waypoint N* point next to every turn. These are removed when you open the file, so it is marked *Modified*; save it to write it without them.
- **Any other file is converted when you open it**, for example a route shared from the Suunto app, a GPX export from Suunto Routeplanner or another planner, or a track. The app converts it silently and only marks the file as *Modified*. Save it to keep the result. The app takes from it:
  - all the points of the original routes and tracks, each with its position and elevation, as one route;
  - waypoints in route order, from *Begin* to *End*, with their name, description and type. *Begin* and *End* are added if the file has none. Route points that carried a name or type become separate waypoints;
  - the route name.

  Everything else is left out: other comments, extensions and other details of points.
- A file in an encoding other than UTF-8 (for example `windows-1250`) is read correctly and saved as UTF-8.
- **Waypoints close to the route are moved onto it**, in every file you open (also one saved by AddTurn GPX). A waypoint up to 20 m from the route line (**Settings → Opening a file**, 0 = off) goes to the nearest place on the line: onto a route point if one is within 1 m, otherwise onto a new route point added there (the shape of the route doesn't change, the elevation is taken between its neighbours). Where the route passes the place more than once (out and back), the waypoint goes onto the pass between its neighbours in the file. A waypoint whose coordinates match a route point but are written differently (`49.12345` / `49.123450`) gets the route point's text. The app says how many waypoints it moved and how far, and one **Undo** reverts it. Waypoints farther away stay where they are and are marked red.

### File format

**Files are saved in the format of a Suunto Routeplanner export**, as a complete new file each time. It is valid GPX 1.1. It follows a sample file said to be the right format for Suunto; whether a Suunto watch handles it better than the earlier format hasn't been tested yet:

- the header of a Suunto Routeplanner export (`creator="Suunto Routeplanner"`, the `suunto-rp` namespace, *Route created with Suunto Routeplanner*) and the route name in the metadata and the route;
- waypoints in groups, each with a comment: *Begin* and *End*, then *Turn guidance waypoints* (the turns with their name and type), then *Route waypoints*. Points of interest (for example *Danger*, *Water point*) are in *Route waypoints* with their own type. Waypoints have no elevation;
- turns made by **Generate turns** with **Add a Crossroads waypoint at every turn** switched on (see *Automatic turn instructions*) each have a *Crossroads* waypoint in *Turn guidance waypoints* too, in the order along the route. When the file is opened, the app recognises them by that group (a Crossroads waypoint you added yourself is in *Route waypoints* and stays yours);
- one route (`<rte>`) with all route points and their elevation;
- **Write waypointIndices** (in **Settings**, off by default): the route also gets the Suunto Routeplanner list `suunto-rp:waypointIndices` with the numbers of the route points with *Begin*, every turn, every point of interest and *End* (not the extra Crossroads waypoints). The Suunto app doesn't write this list and the watch doesn't seem to need it; it may matter when you import the file back into Suunto Routeplanner.

## Garmin watches and FIT files

AddTurn GPX saves routes for Garmin watches as FIT files and can open FIT files too. The route in a FIT file is called a **course**.

### Exporting a course for a Garmin watch

**File → Export FIT** saves the open route as a course (`.fit`, the [FIT format](https://developer.garmin.com/fit/overview/)). It doesn't matter whether you opened the route from a GPX or a FIT file or planned it in the app. The open file doesn't change.

- To get it to the watch: connect the watch to a computer by USB and copy the file to its **GARMIN/NewFiles** folder. The course then appears among the watch's courses and the map screen shows the distance to the next turn. A course copied this way doesn't appear in the Garmin Connect app.
- **Garmin Connect drops the turns:** importing the file in Garmin Connect (web *Training & Planning → Courses → Import*, or the Android app) keeps the route and the points of interest, but removes all turn instructions. Use it only if you don't need the turns.
- The course has all route points with their elevation, and the waypoints as **course points**: turns become turn instructions (left, right, sharp, bear = slight, keep left / right at fork, straight on, U-turn), points of interest get the closest Garmin type (water, food, danger, summit, valley, first aid, aid station, campsite, shelter, overlook, info, transport), other waypoints and roundabouts a general point. The name of the waypoint (or of its type) goes with it.
- Left out: start and finish (a course has them anyway), the generated *Crossroads* waypoints (a Suunto aid) and waypoints away from the route – the message says how many.
- **Settings → Garmin course (FIT)**: **Sport** (Running, Hiking, Cycling, Generic; default Running) and **Speed** (default 10 km/h), which gives the course its times for the Virtual Partner.

### Opening a FIT file

**File → Open** (and dragging the file into the window, *Share* on Android, *Open with* on a computer) also opens a `.fit` file: a **course** (exported from Garmin Connect, from AddTurn GPX or another app) or an **activity** recorded by a watch with GPS. The app recognises the file by its content, not by its name.

- The positions of the file become the route (with their elevation); the **course points** become waypoints. Turns stay turns (left, right, sharp, bear, keep left / right at fork, straight on, U-turn), points of interest get the closest type in the app (summit → Peak, water, food, danger, first aid → Emergency, campsite → Camp, shelter → Lodging, overlook → Sight, transport → Car, info…). A point with no matching type (toilet, bridge, checkpoint, climb category…) becomes a *Waypoint*, or the closest type, named after its meaning when it has no name of its own.
- A file exported by AddTurn GPX opens with the same waypoints: the name of the type it carries gives the exact type back (Hill, Hotel, Roundabout, Crossroads…). Start and finish are added as in any other file; what Export FIT leaves out (generated *Crossroads*, waypoints away from the route) is not in the file.
- The route name is the course name; an activity has none, so it gets the file name.
- The file opens as *Modified*, waypoints close to the route are moved onto it as in any file you open, and **Save** writes a new **GPX** file (named after the route). The `.fit` file is never overwritten.

## Suunto watches

Suunto watches show an instruction (turn left, keep right at a fork, …) and the distance to it while you navigate a route. They only do that for waypoints that meet strict conditions, though (see [How Suunto reads waypoints](#how-suunto-reads-waypoints)), and most GPX files, including many made in other planners, end up with no instructions at all. AddTurn GPX adjusts every route to these conditions, so any GPX file you save is ready for the Suunto app.

**Warning!!!**

1. Of the Suunto watches, I test only on a Race 2.
2. On firmware 2.56.28 I haven't yet found a procedure that reliably makes the watch show the distance to the next turn. This firmware has several bugs, and getting it to work depends on following an exact route-planning procedure. I have managed only once to get the "Distance to next POI/waypoint" field to show the correct distance. Unfortunately, I didn't write down the settings, and since then I haven't been able to repeat it. All I know is that it can work, but I don't know how. The number of possible combinations is very large...

### Recommended workflow (tested on a watch)

**Suunto app → shared link → downloaded GPX file → AddTurn GPX → import into the Suunto app**

This is the path that has been tested on a real watch, with the earlier file format: the watch showed each instruction with its icon and the distance to the next one. Routes from other places (for example a GPX export straight from Suunto Routeplanner, or other planners) are converted when you open them, but this conversion hasn't been tested on a Suunto watch yet. The saved file now uses the Suunto Routeplanner format, which hasn't been tested on a watch yet either (see [File format](#file-format)).

1. **Plan the route in the Suunto app.**
2. **Share the route in the Suunto app.** You get a link like `https://api.sports-tracker.com/apiserver/v2/routes/export/…?brand=SUUNTOAPP&format=gpx-route`.
3. **Open the link in your browser** – it downloads the route as a `.gpx` file – **and open the file in AddTurn GPX** with **File → Open** (on Android also *Share* → *AddTurn GPX*). The app converts it (see [What happens when you open a file](#what-happens-when-you-open-a-file)).
4. **Add the instructions:** choose **Route → Generate turns**; the turns are added at once (one Undo removes them). Or add them yourself by clicking the route.
5. **Click Save.** The route points stay as the Suunto app exported them; the file is saved in the [Suunto Routeplanner format](#file-format).
6. **Import the saved file into the Suunto app** as a route and sync it to your watch.
7. **Don't navigate the route in reverse** (see [Quick start](#quick-start)).

### How Suunto reads waypoints

According to [Suunto's route specification](https://apizone.suunto.com/route-description), a waypoint is imported only if:

- it is a `<wpt>` with **exactly the same coordinates as one of the route points** (`rtept`/`trkpt`), or
- it is a route point that has a `name` or `type`.

The first condition is the most common reason why waypoints from other GPX files disappear on import. AddTurn GPX always places waypoints on route points, copying the coordinates exactly, moves waypoints close to the route onto it when you open a file, and warns you about any waypoint that isn't on one. A waypoint that is only a few metres off the route, or right on the line between two route points far apart, looks fine on a map but is ignored by the watch. A waypoint with no name gets an unnamed instruction. A waypoint with no type becomes a plain *Waypoint*. This was confirmed on real watches: they navigated the route and showed the distance to the next instruction.

### On the watch

![A Suunto watch navigating a route and announcing a sharp right turn 10 m ahead](docs/img/watch-navigation.jpg)

While you navigate the route, the watch announces the instructions from the file:

- **Blue bar at the bottom**: a waypoint is coming up. It shows the waypoint's icon (here a sharp right turn) and the distance to it (10 m).
- **Bottom right field**: the remaining distance to the next waypoint.
- The other fields (heart rate, pace, …) depend on how you set up the watch display.

## Installing on your phone and offline use

The app can be installed like a regular app, with its own icon, and it then works without an internet connection. Map tiles and automatic generation still need a connection.

The app always starts straight away from the copy stored on your device, even with a weak or no signal. New versions are downloaded in the background; when one is ready, the bar *New version available* appears with the installed and the new version (e.g. `v96 → v97`) – tap **Reload** to switch to it (your open route and changes are kept), or ✕ to keep working and get it next time. The installed version is shown at the bottom of **Settings**.

- **Android (Chrome)**: open the app, then use the ⋮ menu → *Install app* (or *Add to Home screen*).
- **iPhone / iPad (Safari)**: Share → *Add to Home Screen*.

If *AddTurn GPX* doesn't appear under *Share* after an update, save your work, remove the app and install it again.

If Chrome on Android says *"This app is already installed"* although it isn't, or *"Could not open app"*, you probably have another app installed from `dushino.github.io` (for example OK Trainer). The app's settings for installation were fixed in November 2026, and Chrome 157 fixed a related bug: update Chrome, remove the app if it's half-installed and install it again. Don't clear Chrome's browsing data to get around it: that also deletes your settings and API key.

## Data and privacy

The app has no server and no user accounts, and it doesn't track you. Your open route, unsaved changes, settings and downloaded road data are stored only in your browser, on your device.

The app talks to other services only for these tasks:

- **Map tiles**: OpenStreetMap, OpenTopoMap or Esri, depending on the selected map.
- **New route** and **Follow roads** in Edit route: send the coordinates of your route points and your API key to [GraphHopper](https://www.graphhopper.com). The key is stored only in your browser.
- **Generate turns**: downloads the map tiles around the route from [OpenFreeMap](https://openfreemap.org) or the [OpenStreetMap vector tiles](https://vector.openstreetmap.org), which reveals the area of the route to these services. Only if both fail are the coordinates of the route sent to the [Overpass API](https://overpass-api.de).

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+Z | Undo |
| Ctrl+Y / Ctrl+Shift+Z | Redo |
| Ctrl+S | Save |
| Ctrl+Shift+S | Save as… |
| Esc | Close the editor or Edit route (first it clears a selected route point); fold the waypoints of a place; remove the place marked in the elevation profile |
| Delete / Backspace | Remove the selected route point in Edit route |
| ↓ / ↑ | Select the next / previous turn, also *Begin* and *End* at the ends of the route (points of interest are skipped; from a selected point of interest, the nearest turn after / before it); the map centres on it |

On a Mac, use Cmd instead of Ctrl.

When you select a turn with the arrows or on the map, the list scrolls so the turn stays visible. If you scroll the panel yourself so that the waypoint editor or the Debug turns card is in view, the panel stays where you put it while you go through the turns with the arrows or on the map. Choosing a waypoint in the list, closing the editor (Esc, a click on an empty place of the map) or scrolling the editor out of view ends this.

## Licence and credits

- AddTurn GPX is licensed under the [GNU GPL v3](LICENSE).
- Map library: [Leaflet](https://leafletjs.com) (BSD 2-Clause, `vendor/leaflet/LICENSE`).
- Icons for points of interest: [Tabler Icons](https://tabler.io/icons) (MIT, `vendor/tabler-icons/LICENSE`).
- Map data and maps:
  - © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL)
  - [OpenTopoMap](https://opentopomap.org) (CC-BY-SA)
  - Satellite imagery © Esri (Source: Esri, Vantor, Earthstar Geographics, and the GIS User Community)
- Route search: powered by the [GraphHopper API](https://www.graphhopper.com), map data © OpenStreetMap contributors.
- Junction data: © OpenStreetMap contributors, via [OpenFreeMap](https://openfreemap.org) (© [OpenMapTiles](https://openmaptiles.org)), the [OpenStreetMap vector tiles](https://vector.openstreetmap.org) or the [Overpass API](https://overpass-api.de).

## For developers

- The whole app is a single `index.html` (HTML, CSS and JavaScript) with no build step and no dependencies apart from the bundled Leaflet. `sw.js` is the service worker for offline use. Increase `CACHE_NAME` whenever the app files change.
- Run it over HTTP, for example `python3 -m http.server` in the project folder, then open `http://localhost:8000`. Opened directly as a file (`file://`), OpenStreetMap blocks the map tiles.
- `samples/` contains test GPX files: Suunto exports, all turn types, roundabouts and points of interest, waypoints defined in route points, a `windows-1250` file and broken files.
- `tests/` contains automated tests. Run them with `node tests/run.mjs tests/tiles.json tests/generator.json tests/editing.json tests/clicks.json tests/categories.json tests/planner.json tests/settings.json tests/shared.json tests/routeedit.json tests/passes.json tests/offline.json`. See [tests/README.md](tests/README.md).
- `docs/dev/` contains development notes: design decisions, progress and the to-do list (in Czech).
