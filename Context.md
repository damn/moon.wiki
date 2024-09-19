# Context

The Context object (also called `ctx` in the code) holds the whole application state in one data structure.

It has the following components after starting the application:

## `:context/assets`

Loads sounds and images.

<details>

<summary> Data </summary>

| Key           | Value         |
| ------------- | ------------- |
| `:asset-manager`  | [com.badlogic.gdx.assets.AssetManager](https://javadoc.io/doc/com.badlogicgames.gdx/gdx/latest/com/badlogic/gdx/assets/AssetManager.html)  |
| `:sound-files`  | Asset paths as strings  |
| `:texture-files`  | Asset paths as strings  |
</details>

## [:context/assets](https://github.com/damn/core/wiki#contextassets): Loads textures and sound files.
## [:context/config](https://github.com/damn/core/wiki#contextconfig): Sets dev or production mode
## [:context/graphics](https://github.com/damn/core/wiki#contextgraphics): ?
## [:context/screens](https://github.com/damn/core/wiki#contextscreens): Different screens like main-menu, options, etc.
## [:context/tiled-map-renderer](https://github.com/damn/core/wiki#contexttiled-map-renderer): Allows rendering of ... (unneceessary to mention?)
## [:context/vis-ui](https://github.com/damn/core/wiki#contextvisui): Loads GUI library skin
## [:context/properties](https://github.com/damn/core/wiki#contextproperties): All properties items, this, that,
## [:context/state](https://github.com/damn/core/wiki#contextstate): Reference for GUI



