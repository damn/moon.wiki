# Outline of Architecture

## app.start/-main

```clojure
(defn -main []
  (db/load! config/properties)
  (lwjgl3/application (application-listener)
                      config/lwjgl3))
```

* So the main parts of the application are:

    * 🗂️ properties db
    * 🎮 libgdx application

## 🗂️ properties db

?

## 🎮 libgdx application

Let's have a look at `app.start/application-listener`:

```clojure
(defn- application-listener []
  (proxy [ApplicationAdapter] []
    (create []
      (assets/load (app.assets/search config/resources))
      (g/load! config/graphics)
      (vis-ui/load! config/skin-scale)
      (screen/set-screens! [(main-menu/create)
                            (map-editor/create)
                            (property-editor/screen)
                            (world-screen/create)])
      ((world-screen/start-game-fn :worlds/vampire)))

    (dispose []
      (assets/dispose)
      (g/dispose!)
      (vis-ui/dispose!)
      (screen/dispose-all!))

    (render []
      (g/clear-screen)
      (screen/render! (screen/current)))

    (resize [w h]
      (g/resize! [w h]))))
```
