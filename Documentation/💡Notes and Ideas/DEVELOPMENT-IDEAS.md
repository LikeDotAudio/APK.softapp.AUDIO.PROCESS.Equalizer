# Development ideas — AUDIO.PROCESS.Equalizer

These are directions that the code shows. They are not a plan. Plans live only in the root `roadmap.htm`.

- **One engine, several doors.** The desk window, the desktop icon and the deep link draw one faceplate over one engine. A change in the Sampler reaches all three.
- **A generic plugin contract.** The engine registers parameters. A panel can draw them with no special code (`AUDIO.Sampler/libControl/Effects/PluginHost/oaPlugin.js`).
- **The effect.** A console can drive the equalizer over the bus (`oaEqBridge.js`). The bridge only receives, so a console write cannot echo back.
- **Pointer, not copy.** The repository keeps the tile in the place where people look. One key in `display.json` can point it elsewhere.
