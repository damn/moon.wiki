# Outline of Architecture

## app.start/-main

```clojure
(defn -main []
  (db/load! config/properties)
  (lwjgl3/application (application-listener) config/lwjgl3))
```

* So the main parts of the application are:

    * 🗂️ properties db
    * 🎮 libgdx application
