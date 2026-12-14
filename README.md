# ORRERY for macOS and CrossOver

This fork of [TerjeRu/orrery](https://github.com/TerjeRu/orrery) runs on macOS while you play Elite Dangerous in CrossOver. It reads the game’s journal from your bottle and draws a live, interactive map of the system you’re exploring.

## What’s different in this fork

- **Explore at any scale.** Switch between compact orbits, true distances and a fully to-scale view of bodies and rings. Select a tiny body’s diamond marker and choose **Zoom to body**, or zoom to an asteroid belt to see its extent.
- **Navigate complex systems.** Use **Browse bodies** to follow planets, moons and binary pairs through the hierarchy. Show barycenters and the system grid, align the camera with a selected orbit, or pan and pinch to zoom. Labels appear as bodies spread apart. You can resize labels and controls independently.
- **Watch an orbit unfold.** Select a body and choose **Use as time reference**. At 1×, one orbit takes 30 seconds. Pause, reverse or change speed while the rest of the system moves on the same clock. **Live time** returns to the present.
- **Keep your scans when you jump back.** The watcher remembers up to 128 systems in memory until you restart it or change commanders. **Find system (EDSM)** lets you browse another system while live updates continue in the background.
- **Fill gaps in the map.** Enable EDSM, Spansh or EDGIS under **Settings → Data** and refresh on demand. Local scans take priority. The fork recovers missing orbital groups, corrects orbital angle handling and flags estimated positions when a provider lacks reliable timing data.

## Run on macOS

With Node.js 20 or newer, run these commands from the fork’s `macos` branch:

```sh
npm install
npm start
```

Open [the local map](http://127.0.0.1:47821/) in your browser. For a desktop window, use `npm run electron:dev` in place of `npm start`.

Both modes look for a CrossOver bottle named `Elite Dangerous` by default:

```text
~/Library/Application Support/CrossOver/Bottles/Elite Dangerous/drive_c/users/crossover/Saved Games/Frontier Developments/Elite Dangerous
```

If your journals live elsewhere, point the watcher at the folder containing your `Journal.*.log` files:

```sh
ORRERY_JOURNAL_DIR="$HOME/path/to/journals" npm start
```

The [fork workflow](CONTRIBUTING.md) keeps `main` aligned with upstream and integrates changes on `macos`. AI coding agents implement, test, document and manage this fork’s changes under human direction.

---

**Upstream README** · The original [TerjeRu/orrery README](https://github.com/TerjeRu/orrery/blob/main/README.md) follows unchanged. Its Windows downloads, controls and privacy notes describe the upstream version. This fork can also contact Spansh and EDGIS when enabled, and a manual system search queries EDSM even when automatic backfill is off.

# ORRERY

**[⬇ Download for Windows](https://github.com/TerjeRu/orrery/releases/latest)** — installer or portable, no Node or terminal required.

<img width="1280" height="720" alt="orrery2" src="https://github.com/user-attachments/assets/e72d844e-cc12-4119-a7ea-316d601affa9" />

<br>
<br>

You jump into a system, honk, and get handed forty names that look like `Col 285 Sector TI-U b18-2 A 12 e a`. Somewhere in that list is the one moon worth landing on. ORRERY reads your journal and draws the system instead: real orbits, real positions, updating as you fly. It's built to sit on a second monitor and be glanced at rather than read.
<br>
<br>

<img width="1913" height="913" alt="image" src="https://github.com/user-attachments/assets/589eb7f7-c2bf-408e-983d-d40a263f0dd8" />
<img width="950" height="851" alt="image" src="https://github.com/user-attachments/assets/4bd1a514-e51e-4174-93b3-bf15bbb96a32" />
<img width="304" height="358" alt="image" src="https://github.com/user-attachments/assets/9f8e10c3-77db-4240-9a8d-1f840bba5e02" />

<br>
<br>

## What it does

A small watcher process tails your journal folder and pushes what it finds to a browser page. Jump somewhere new and the map follows you there; scan a body and it appears in place. If the game isn't running you still get a demo system to poke at, so the page is never empty.

It also pays attention to what you've been doing lately. A few `ScanOrganic` events in the last ten minutes and it switches to exobiology, where bodies with biological signals light up and each species shows how far along its three samples you are. Launch a prospector limpet and it flips to mining, where ringed bodies come forward and pristine reserves glow. Collect a bounty and it moves to combat: system security, which factions are at war, whether there's a nav beacon, what you've earned this session. Exploration is the default, and in every mode, regardless of what else is highlighted, undiscovered bodies, unmapped bodies, Earth-likes, water and ammonia worlds and terraformables keep their glow. Those are never filtered away. If the guessing annoys you, pin a mode by hand.

The naming problem is the part this was really built for. Procedural names are impossible to hold in your head, so the map leans on position, colour and icon, keeps the text short (the system prefix is stripped, since you already know which system you're in), and lets you rename anything you like. Call something "money moon" and it stays "money moon" in that system forever.

There's a time warp slider running up to 100,000× if you want to watch the system actually move, orbit ellipses so the structure reads even when the bodies themselves are small, and two scale modes: a compressed one where everything is visible at once, and a true-distance one that shows you how much emptiness is really out there. EDSM can optionally fill in bodies you haven't scanned yourself, drawn as dim wireframes so you can tell at a glance what's yours and what's borrowed.

Smaller things: four colour schemes, a legend you can hide, quiet audio pings for first discoveries and bio signals (silent unless you ask for them). It renders on demand and caps at 30fps, so it isn't quietly stealing frames from the game.

## How accurate is it?

The orbits are real. Every `Scan` event carries a full Keplerian element set and ORRERY uses all of it, solved properly and propagated from the timestamp on the scan itself, so warping forward a year puts things where they would actually be instead of accumulating drift. Binaries and co-orbiting moon pairs orbit their real barycentres.

Scale is the part that isn't honest, and the panel says so while it's happening. A real system spans about seven orders of magnitude between a tight moon orbit and a wide binary separation, so the default view compresses distances logarithmically, per orbit rather than globally, which keeps a moon visible beside its planet however far that planet sits from its star. Ordering always survives: further away is always drawn further away. Switch on true distances for an honest linear scale. Body sizes are exaggerated in both modes.

Bodies filled in from EDSM are marked as approximate. The shape and size of the orbit are right, but EDSM doesn't record where along that orbit a body currently is, so it gets parked at periapsis and drawn as a wireframe.

[TECHNICAL.md](TECHNICAL.md) has the math, the journal format quirks and the detail behind all of this.

## Privacy

Everything stays on your machine. The watcher listens on 127.0.0.1 and nowhere else. The only network call in the entire application is the EDSM lookup, it's off by default, and the checkbox says "(network)" so you always know when it's on.

## Running it

You need a PC copy of the game — journals don't exist on console, and the exobiology features need Odyssey.

The easiest way in is the [latest release](https://github.com/TerjeRu/orrery/releases/latest): grab the installer or the portable exe, run it, and you're looking at your current system. Nothing else to install, Node is bundled inside. It's an unsigned build, so Windows SmartScreen will complain the first time — "More info," then "Run anyway."

If you'd rather run it from source, you need Node 20 or newer. Double-click `Start Orrery.cmd` and the first run installs dependencies, starts the server, and opens the page for you. From a terminal it's:

```sh
npm install
npm start
```

Leave it running while you play. Drag to orbit, scroll to zoom, click a body for its details.

To build your own installer instead of using the release, `npm run electron:build` does the same packaging locally (NSIS installer and a portable exe, both land in `dist-installer/`).

To hack on it, `npm run dev --workspace=ui` gives you Vite with hot reload on port 5173, and `npm run watch --workspace=watcher` runs the journal watcher separately alongside it. `npm run electron:dev` runs the Electron shell against the built UI. `npm test` runs the test suite.

## Data sources

This project uses journal data generated by Elite Dangerous. Where scan data is missing or 
incomplete in local journal logs, system and body data is backfilled using the EDSM 
(Elite Dangerous Star Map) API — https://www.edsm.net/

EDSM is a community-run project. If you find this tool useful, consider supporting them.

## License

MIT.
