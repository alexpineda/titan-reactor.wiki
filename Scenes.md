Scenes in Titan Reactor are areas of logic that setup a particular game loop or process. They are "unaware" of other scenes. See [`renderer/scenes`](https://github.com/imbateam-gg/titan-reactor/tree/dev/src/renderer/scenes) for code. All scenes are loaded and transitioned using the [`scene-store`](https://github.com/imbateam-gg/titan-reactor/blob/dev/src/renderer/stores/scene-store.ts).

The scenes in Titan Reactor:

- `prehome-scene`
> The first scene loaded showing the imbatam logo. This waits for initial settings and assets to load. If there is a misconfiguration, it will show an error to the user until the configuration is correct in order to proceed to any other scene.
- `home-scene`
> The home page of the application. This shows the application title, social links, and in the future perhaps an integrated menu.
- `replay-scene`
> The replay scene which uses `game-scene` under the hood. The game data is loaded from the replay in `replay-scene-loader`.
- `map-scene`
> The mapscene which uses `game-scene` under the hood. The game data is loaded from the map in `map-scene-loader`.
- `interstitial-scene`
> The loading screen in between scenes when a new map or replay is loaded.