# Castle Defense

[Play Castle Defense in your browser](https://rupertgermann.github.io/castle-defense/)

Build towers along the roads and defend the gate through 15 waves. Each enemy that reaches the gate reduces your keep strength. You lose at zero. Finish with at least 80% of your starting strength to earn all three crowns.

## How to play

Choose a battlefield on the title screen and set the difficulty to Squire, Knight or Lord. With a keyboard, press Tab to move between the two settings. Use the left and right arrow keys to change each one. Select **Defend the Keep** or press Enter to load the battlefield and start the siege.

1. Click or tap a stone build site. Hover over a tower or focus it to see its stats and range. Click to build. On a touchscreen, tap the tower to preview it, then tap **Build**.
2. Take as much time as you need to build. Select **Sound the Horn** to start the first wave.
3. Spend gold on new towers or select a tower to upgrade it. To sell a tower, select **Sell**, then **Confirm sale**. You get part of the cost back.

Between waves, you have 25 seconds to build. Sound the horn early to earn 1.5 gold per second left on the clock, rounded to the nearest whole coin.

### Controls

| Input | Action |
| --- | --- |
| Drag | Rotate the camera |
| Right-drag or drag with two fingers | Pan |
| Scroll or pinch | Zoom |
| Double-click | Reframe the camera |
| O or Home | Show the whole battlefield |
| Tab or Shift+Tab | Move between controls and tower choices |
| Arrow keys | Move between build sites when the battlefield has focus |
| 1 through 6 | Build the matching tower on the selected site or the site under the pointer |
| U | Upgrade the selected tower |
| S twice | Sell the selected tower |
| Space | Sound the horn when the battlefield has focus |
| F | Cycle through 1×, 2× and 3× speed |
| P | Pause or resume |
| M | Mute or unmute |
| Escape | Clear the selection. With nothing selected, toggle pause. |

The siege continues while you choose or inspect a tower. Announcements wait until you close the menu or tower card. Switching tabs pauses the siege. While paused, you cannot build or manage towers. To abandon a siege, choose **Restart the siege** or **Change battlefield or difficulty** in the pause menu. Press the same button again to confirm.

Sound starts after your first interaction. Local storage holds your mute setting and your best crown count for each battlefield and difficulty. Session storage keeps your battlefield and difficulty choices for the current tab. You can still play if the browser blocks storage.

## Battlefields

Each set of screenshots shows the title screen, a wave in progress and a selected tower. The battles use Squire difficulty with the usual starting gold and tower costs.

### Dawnhold

Defend the river keep and its village roads.

![Dawnhold title screen](docs/screenshots/castle-intro.jpg)

<p>
  <img src="docs/screenshots/castle-battle.jpg" alt="A wave attacks Dawnhold" width="49%">
  <img src="docs/screenshots/castle-tower.jpg" alt="Tower range and upgrade costs at Dawnhold" width="49%">
</p>

### Frostmere

Hold the fortress above the snowy mountain pass.

![Frostmere title screen](docs/screenshots/frostmere-intro.jpg)

<p>
  <img src="docs/screenshots/frostmere-battle.jpg" alt="A wave attacks Frostmere" width="49%">
  <img src="docs/screenshots/frostmere-tower.jpg" alt="Tower range and upgrade costs at Frostmere" width="49%">
</p>

### Saltreach

Guard the coastal fortress and its three approaches.

![Saltreach title screen](docs/screenshots/saltreach-intro.jpg)

<p>
  <img src="docs/screenshots/saltreach-battle.jpg" alt="A wave attacks Saltreach" width="49%">
  <img src="docs/screenshots/saltreach-tower.jpg" alt="Tower range and upgrade costs at Saltreach" width="49%">
</p>

## Run locally

Use Node.js 24 and npm. Run these commands in the repository root.

```sh
npm ci --prefix work
node work/preview.mjs
```

Open [the local preview](http://127.0.0.1:32947/). The server builds `outputs/castle-defense.html` before it starts and rebuilds when you edit a game source file. Reload the page to see changes. Reloading discards the current siege. If you edit `work/build.mjs` or `work/preview.mjs`, stop the server with Ctrl+C and start it again.

The server needs port 32947 on `127.0.0.1`. It serves the game without caching at `/` and `/castle-defense.html`. Other paths return 404. Add `?level=frostmere` to either route to [open Frostmere](http://127.0.0.1:32947/?level=frostmere). Use `castle` for Dawnhold or `saltreach` for Saltreach.

## Build an offline copy

After installing dependencies, run the build.

```sh
node work/build.mjs
```

Open `outputs/castle-defense.html` in a browser or share the file on its own. It includes the game code, Three.js, shaders and styles. The game generates its models, textures and audio at runtime. Edit the source files in `work/`. Each build replaces the generated HTML.

Use `node work/build.mjs [name] [--watch]` to choose a filename or rebuild on changes. Omit the `.html` extension. Git ignores builds whose names start with `dev-`.

```sh
node work/build.mjs dev-example --watch
```

This writes `outputs/dev-example.html` and watches the files that `work/game/main.js` imports, including indirect imports. Changes to tests and documentation do not trigger a build. The watcher runs without a server. The local preview already watches the default build, so avoid running a second watcher for the same file.

If the first build fails, the watcher exits. If a later build fails, the watcher reports the error and keeps the last working HTML file. Save a fix to build again.

## Source files

| Path | What it does |
| --- | --- |
| `work/game/main.js` | Starts the game and updates it each frame |
| `work/game/core.js` | Shares game state, events and enemy lanes |
| `work/game/siege.js`, `waves.js` | Set difficulty, schedule waves and track gold, keep strength and crowns |
| `work/game/enemies.js` | Moves enemies and handles damage |
| `work/game/towers-rules.js`, `towers.js` | Handle tower purchases, targeting, projectiles and impacts |
| `work/game/ui.js`, `ui-style.js` | Handle input and draw the menus and on-screen controls |
| `work/game/fx.js`, `audio.js`, `audio-synth.js` | Create visual effects and synthesize sound with Web Audio |
| `work/game/*-models.js` | Build enemy and tower models |
| `work/scene.js` | Sets up the renderer, camera, materials, geometry helpers and render loop |
| `work/worlds/` | Builds the battlefields and their shared fortress structures |
| `work/level.js` | Defines the battlefields and selects one at page load |
| `work/build.mjs`, `preview.mjs` | Bundle the game, watch source files and serve the local preview |

The render loop targets 60 updates per second. It stops drawing when the tab is hidden and resets its clock when visibility changes. The scheduler caps each frame at 100 milliseconds of elapsed time before applying the game speed. Pausing stops the simulation clock. The browser's reduced motion setting turns off world animation.

The [module contract](work/game/CONTRACT.md) describes the game interfaces, events, world data and debugging tools.

## Check your changes

### Tests without a browser

```sh
node work/build-test.mjs
node work/perf-scheduler-test.mjs
node work/siege-test.mjs
node work/towers-test.mjs
```

- The build test runs a temporary preview on a free port. It checks custom filenames, routes, query parameters and rebuilds. It checks that a syntax error leaves the last working build intact and that rebuilding resumes after a fix.
- The scheduler test checks frame timing.
- The siege test uses the game's wave tables to check waves, the horn, gold, keep strength and crowns.
- The tower test uses a straight road to check costs, refunds, targeting, impacts and fire pools.

### Browser tests and screenshots

`npm ci --prefix work` installs Playwright. Install Chromium once, then build the HTML file you want to test. The browser tools use Metal on macOS and the browser defaults elsewhere.

```sh
npm exec --prefix work -- playwright install chromium
node work/build.mjs
node work/shot.mjs castle-defense work/shots/title.png --size 1600x900
```

For commands that take `name`, use the filename in `outputs/` without `.html`. For `level`, use `castle`, `frostmere` or `saltreach`.

| Command | What it checks or saves |
| --- | --- |
| `node work/sky-light-test.mjs [name]` | Checks all three skies for browser errors and PMREM filter warnings. The default build is `castle-defense`. |
| `node work/gallery.mjs` | Updates the nine images in `docs/screenshots/` and records the SHA-256 checksum of the HTML and scene state in `manifest.json`. It fails on browser errors or external HTTP requests. |
| `node work/shot.mjs <name> <out.png> [--size 1600x900] [--eval "<js>"] [--wait 3000]` | Runs optional JavaScript before taking a screenshot. The wait time is in milliseconds. |
| `node work/playtest.mjs [name] [speed] [level]` | Plays a siege using game controls. It defaults to `castle-defense` at 3× speed. Create `work/shots/play/` first. |
| `node work/game/audio-test.mjs [name] [level]` | Checks sounds and mixes for clipping, silence and duration. Build `dev-audio` first or pass another name. |
| `node work/ux-test.mjs [name]` | Checks keyboard focus, pause, tower controls, touch layouts, results, restart and storage failures. It defaults to `dev-polish` and saves results in `work/shots/ux/<name>/`. |
| `node work/drive.mjs <steps.mjs> [--size 1440x900] [--level frostmere] [--touch] [--out run] [--html castle-defense]` | Runs scripted steps and saves screenshots in `work/shots/ux/<out>/`. The default export of the steps file is an async function that receives `{ page, shot, padXY, wait }`. |
| `node work/perf.mjs [name] [level]` | Measures rendering time on the GPU and counts draw calls and triangles during battle. |
| `node work/perf-full.mjs <before.html> [after.html] [rounds] [report.json]` | Measures full frames across all battlefields. By default it compares the first file with itself for five rounds and writes `/tmp/castle-perf.json`. |
| `node work/perf-verify.mjs <before.html> <after.html> [output-dir]` | Compares gameplay and rendered pixels under the same conditions. It writes results to `/tmp/castle-perf-verify` by default. |

To test audio on Dawnhold, build and run the audio test with the same name.

```sh
node work/build.mjs dev-audio
node work/game/audio-test.mjs dev-audio castle
```

Review screenshots and play a siege to check visual changes. Skip `work/verify.mjs`. It expects a different game file, `outputs/castle-at-dawn.html`, with no visible text.

### Pre-push hook

Install the [pre-push hook](.githooks/pre-push) once per clone. The command below replaces any existing pre-push hook. If you have one, merge the scripts by hand instead.

```sh
install -m 755 .githooks/pre-push "$(git rev-parse --git-path hooks/pre-push)"
```

For each branch you push, the hook copies the commit to a temporary directory and installs the locked build dependencies there. It runs the four [tests without a browser](#tests-without-a-browser), then builds the offline game. A failure stops the push. The hook leaves your working files and local build unchanged.

## Publishing

The [deployment workflow](.github/workflows/pages.yml) runs on pushes to `master`. Pull requests skip it. The workflow runs the same four tests and builds the game. If a test or the build fails, the previous version stays online.

GitHub Pages serves the game as `index.html` and [the link preview image](docs/social.jpg) as `social.jpg`. After deployment, the workflow sends the same `index.html` to the existing `html5` channel on [itch.io](https://rupger.itch.io/castle-defense).

To republish, open **Actions**, select **Deploy game to GitHub Pages** and run it on `master`. This also runs the itch.io job.

## License

The [MIT license](LICENSE) covers the source code and gameplay screenshots. Three.js has its own [MIT notice](THIRD_PARTY_NOTICES.md). The offline HTML includes both licenses.

The [publication review](docs/publication-review.md) lists the checks and remaining release decisions.
