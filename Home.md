# 🖥️ Application
* [start-app!](https://damn.github.io/clojure.gdx/clojure.gdx.html#var-start-app.21)

Args?
`properties.edn`
??
What is there and how do I create this? => No components documentation !

``` clojure
(def-attributes
  :fps          :nat-int
  :full-screen? :boolean
  :width        :nat-int
  :height       :nat-int
  :title        :string
  :app/lwjgl3 [:map [:fps
                     :full-screen?
                     :width
                     :height
                     :title]]
  :app/context [:map [:context/assets
                      :context/graphics
                      :context/screens
                      :context/config
                      :context/vis-ui
                      :context/tiled-map-renderer]])

(def-type :properties/app
  {:schema [:app/lwjgl3
            :app/context]
   :overview {:title "Apps" ; - only 1 ? - no overview - ?
              :columns 10}})

So:
{:app/lwjgl3
              {:title "Core",
               :width 1440
               :height 900,
               :full-screen? false,
               :fps 60}
:app/context { .??.. }
}

```

* [exit-app!](https://damn.github.io/clojure.gdx/clojure.gdx.html#var-exit-app.21) 

* [app-state](https://damn.github.io/clojure.gdx/clojure.gdx.html#var-app-state) 
* [post-runnable!](https://damn.github.io/clojure.gdx/clojure.gdx.html#var-post-runnable.21) 


## 

* [delta-time](https://damn.github.io/clojure.gdx/clojure.gdx.html#var-delta-time) 