# Furious Roads

A browser racing game for Android, tablet and desktop. One HTML file (`index.html`), plus a manifest, icon and service worker so it can be installed and played offline.

## Controls

**Touch (phone and tablet)**
- LEFT / RIGHT: steer
- GAS / BRAKE: throttle and brake
- DRIFT: handbrake slide
- NOS: nitrous (three charges per run)
- Split-screen: Player 2's buttons sit upside down along the top edge

**Keyboard (desktop)**
- Arrow keys or WASD: steer, throttle, brake
- Space: drift
- Shift or N: NOS
- R: restart the current run
- Esc: menu / pause
- Split-screen: Player 1 uses the arrows (Enter for NOS, Right Shift to drift). Player 2 uses WASD (Left Shift for NOS, Space to drift)
- Walking the garage: arrows or WASD to move; tap USE near your car or the shelf

## How to run

**Locally:** open `index.html` in a browser. It loads Three.js from a CDN, so the first run needs internet access.

**Installed (recommended):** host the folder on any HTTPS server (GitHub Pages, Netlify, your own site). Open it on a phone and choose "Add to home screen". Once loaded, it runs offline.

Quality is set in the menu: Auto, Low, Med or High. Changes apply after reloading. Battery saver caps the frame rate at about 30 fps.

## Modes

- **Time Trial:** three laps against the clock.
- **Street Race:** three laps against three rivals.
- **Career:** five chapters with radio dialogue. Chapter 5 is a boss race.
- **Free Roam:** open circuit with traffic. Four districts earn reputation, which unlocks better parts. Six roadside barn finds.
- **Survival:** traffic plus police. Heat rises with speed and near misses. Spike strips from heat 1 puncture a tyre and cut top speed. Roadblocks from heat 2; helicopter at heat 4.
- **Challenges:** Drift Trial, Speed Trap, Jump Challenge, Delivery Run.
- **Split-screen race:** two players on one device.

Also: a walkable garage, a livery editor with build codes, photo mode with filters, and a replay of your last 8 seconds after each run.

## Adding a car

Open `index.html` and find the `CARS` array. Add an entry in the same form:

```js
{ name: "Your Car", w: 2.0, l: 4.4, lift: 0, power: 600, weight: 1400, drive: "RWD", grip: 1.05 }
```

- `w`, `l`: body width and length in metres
- `lift`: ground clearance (use 0.3 or more for off-road cars)
- `power`, `weight`: drives acceleration and top speed
- `drive`: one of `RWD`, `FWD`, `AWD`, `4WD`, `MR`
- `grip`: 1.0 is average; higher holds the road better

Then bump the cache version in `sw.js` (the `VERSION` line) so installed copies update.

## Adding a part

Parts are arrays near the top of `index.html`: `SPOILERS`, `RIMS`, `EXHAUST`, `PAINTS` and `STRIPES`. Add an entry with a name and a cost. To require a district reputation, add a line to `PART_REQ`:

```js
'spoiler:4': ['Town', 4]   // spoiler index 4 needs Town reputation 4
```

## Known limitations

This build is a working slice of the full design. These items are simplified or missing:

- **Cars:** 31 cars with distinct stats. Most share one body shape; only width, length and height differ.
- **Physics:** an arcade model. There is no per-wheel tyre model, weight transfer, or suspension travel.
- **Damage:** a single health value that lowers handling. No visible per-part damage.
- **World:** one circuit with four districts. No open desert beyond the road.
- **Time of day:** three fixed lighting presets, not a day cycle or weather.
- **Cops:** a pursuit with roadblocks and a helicopter. Cops aim ahead of you and ease off when close. A cop that can't see you for 4 seconds gives up and your heat drops a level. Sight is blocked by rocks and cut at 75 m.
- **Traffic:** cars follow lanes, ease off when you're close ahead, and pull out to pass slower cars when the other lane is clear. They don't brake for each other in a pile-up.
- **Ghosts and leaderboards:** not included. Best times are saved only in your browser.
- **Daily and weekly challenges, and the weekly boss event:** not included.
- **Loading:** a short loading screen with a random tip shows until the first frame draws.
- **Visuals:** bloom, heat haze, motion blur and vignette. Dust, tyre smoke, dents and mud build-up are in, taking the lead on the final lap triggers a short slow-motion beat, the camera swings out during drifts, and big crashes cut to a low side-on view for a moment. No paint chips. Barriers, dashes and rocks are instanced to cut draw calls. Not yet profiled on real devices, and there's no level-of-detail system.
- **Liveries:** stripes, two-tone and custom colour. No decal layers or number plates. Build codes are not signed.
- **Audio:** per-car engine voices, gear shifts and tyre squeal are synthesised. Music is a kick beat. Radio DJs use text only.
- **Split-screen:** both players drive the same car model. Players can drive through each other.
- **Replay:** records your car only, for the last 8 seconds.
- **Gamepad:** not supported.
- **Install:** the service worker caches the app shell and assets it has fetched. Offline play works after one online visit.
- **Testing:** verified for syntax, not yet played on real devices. Expect bugs, especially in split-screen and the walkable garage.
