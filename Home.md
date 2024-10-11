Hello

```clojure
(defn start-app! [& {:keys [resources properties graphics screen-ks ui] :as config}]
  (load-properties-db! properties)
  (Lwjgl3Application. (proxy [ApplicationAdapter] []
                        (create []
                          (load-assets! resources)
                          (load-graphics! graphics)
                          (load-ui! ui)
                          (load-screens! screen-ks))

                        (dispose []
                          (dispose! assets)
                          (dispose-graphics!)
                          (dispose-ui!)
                          (dispose-screens!))

                        (render []
                          (ScreenUtils/clear black)
                          (screen-render! (current-screen)))

                        (resize [w h]
                          (vp-update! (gui-viewport) [w h] :center-camera? true)
                          (vp-update! (world-viewport) [w h])))
                      (lwjgl3-app-config config)))
```