The starting point of the application is [`app/-main`](https://github.com/damn/core/blob/19f5b3d5ceae898999274edb45ebc1bef7ab0331/src/app.clj#L55):

```clojure
(defn -main [& [file]]
  (require-all-components!)
  (let [ctx (assoc (ctx/->Context)
                   :context/properties
                   (properties/create {:file file
                                       :types [:properties/app
                                               :properties/audiovisuals
                                               :properties/creatures
                                               :properties/items
                                               :properties/projectiles
                                               :properties/skills
                                               :properties/worlds]}))
        app (ctx/property ctx :app/core)]
    (lwjgl3/->application (->application (safe-merge ctx (:app/context app)))
                          (lwjgl3/->configuration (:app/lwjgl3 app)))))
```

The argument is a [properties edn file](https://github.com/damn/core/blob/main/resources/properties.edn) which can be seen as the game content database.

To understand the architecture let's look at the source folder:

```
▾ src/
  ▸ components/
  ▸ core/
  ▸ dev/
  ▸ gdx/
  ▸ mapgen/
  ▸ math/
  ▸ utils/
    app.clj
    dev.clj
    dev_loop.clj
```

## Components

These namespaces are the components which extend the objects which are defined in core. See core.component.

## Core

Main application objects and protocols.

## gdx

libgdx helper classes to make interop easier.

## mapgen

World generation code.
