Please use the sidebar for more information. The following is a rough overview of the implicit design over the overall system:

- Bootup
> Electron `main/index.ts`, settings loading, browser window creation and running `titan-reactor.ts`

- Scene Management
> Loading scene -> Home Page -> (once user loads a map or replay) -> Interstitial Scene -> Replay Scene or Map Scene

> The core logic can be found in `stores/scene-store`. 
- Map & Replay Loading
> Map and Replay are just scenes. So their respective scene loaders, `replay-scene-loader` and `map-scene-loader` will handle the loading process. These are kicked off by global events `load-map-file` and `load-map-file` which are handled in `titan-reactor.ts`.

- Game Management
> Once all assets are loaded, the game must be run! The core kickoff is in `game-scene` and `world-composer`. Where `game-scene` is the common API for the map and replay scenes, `world-composer` is the "engine" used by game-scene.
- Asset Management
> Global assets include things like DAT data (bwDat), and anim/grp files. Map textures etc. are regenerated on load and not cached. Key components are `assets.ts` for loading, `game-store` for read/write.
- OpenBW
> We use a WASM openbw build and map over the heap memory. See `openbw.ts` and `openbw-composer`. The structures that map over openbw can be found in `buffer-view` folder. These are used by the various composers, particularly `scene-composer`.
- Global Events
> Global events include system-type events, user menu actions like load replay, or macro and plugin events. See `global-events.ts`.
- World Events
> World events are in game events that are triggered (eg. unit died) that plugins and macros can observe and react to. The game management also uses these events for coordination amongst different systems.
- Settings
- Plugins & Macros
> Plugins are external programs that can be loaded during game time that affect UI, camera, and game state. They are initially loaded by `plugin-manager.ts` on the main app.
> Macros are very similar to plugins but are managed and created internally by the user. They are initiated via triggers like hotkeys or world events.
- Plugin Runtime
> The Plugin UI runtime is managed by `plugin-system-ui.ts`. It is responsible for setting up the iframe for HUD/UI overlay and message passing. `server.ts` is responsible at runtime for loading and transpiling these jsx based plugins.
- Plugin Host (Native Plugins)
> The Plugin Host is what manages plugins that access game state (otherwise known as native plugins). This is managed by `plugin-system-native.ts` and it's responsible for initiating these plugins, and calling hooks and events on them.
- Command Ceneter
