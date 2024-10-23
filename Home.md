# Outline of Architecture

## app.start/-main

```clojure
(defn -main []
  (db/load! config/properties)
  (when SharedLibraryLoader/isMac
    (dock-icon/set config/dock-icon)
    (.set Configuration/GLFW_LIBRARY_NAME "glfw_async")
    (.set Configuration/GLFW_CHECK_THREAD0 false))
  (lwjgl3/application (application-listener)
                      (lwjgl3/config config/lwjgl3)))
```
