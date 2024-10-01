* this nice: https://clojure.org/api/cheatsheet
* too many arrows `->actor` https://stuartsierra.com/2016/01/09/how-to-name-clojure-functions

# app
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>app-state</code> An atom referencing the current Context. Only use by ui-callbacks or for development/debugging.
  Use only with (post-runnable! & exprs) for making manual changes to the ctx. </summary> 

```clojure
(def
  ^{:metadoc/categories #{:cat/app}}
  app-state
  "An atom referencing the current Context. Only use by ui-callbacks or for development/debugging.
  Use only with (post-runnable! & exprs) for making manual changes to the ctx."
  (atom nil))
```

</details>
<details>
 <summary> <code>exit-app!</code>  </summary> 

```clojure
(defn exit-app!
  {:metadoc/categories #{:cat/app}}
  []
  (.exit Gdx/app))
```

</details>
<details>
 <summary> <code>post-runnable!</code>  </summary> 

```clojure
(defmacro post-runnable!
  {:metadoc/categories #{:cat/app}}
  [& forms]
  `(.postRunnable Gdx/app (fn [] ~@forms)))
```

</details>
<details>
 <summary> <code>start-app!</code> Validates all properties, then creates the context record and starts a libgdx application with the desktop (lwjgl3) backend.
Sets [[app-state]] atom to the context. </summary> 

```clojure
(defn start-app!
  "Validates all properties, then creates the context record and starts a libgdx application with the desktop (lwjgl3) backend.
Sets [[app-state]] atom to the context."
  {:metadoc/categories #{:cat/app}}
  [properties-edn-file]
  (let [ctx (map->Context (->ctx-properties properties-edn-file))
        app (build-property ctx :app/core)]
    (Lwjgl3Application. (->application-listener (safe-merge ctx (:app/context app)))
                        (->lwjgl3-app-config (:app/lwjgl3 app)))))
```

</details>

</details>

# component
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>component-attributes</code>  </summary> 

```clojure
(def component-attributes {})
```

</details>
<details>
 <summary> <code>defcomponent</code> Defines a component with keyword k and optional metadata attribute-map followed by system implementations (via defmethods).

attr-map may contain `:let` binding which is let over the value part of a component `[k value]`.

Example:
```clojure
(defsystem foo "foo docstring." [_])

(defcomponent :foo/bar
  {:let {:keys [a b]}}
  (foo [_]
    (+ a b)))

(foo [:foo/bar {:a 1 :b 2}])
=> 3
``` </summary> 

```clojure
(defmacro defcomponent
  "Defines a component with keyword k and optional metadata attribute-map followed by system implementations (via defmethods).

attr-map may contain `:let` binding which is let over the value part of a component `[k value]`.

Example:
```clojure
(defsystem foo \"foo docstring.\" [_])

(defcomponent :foo/bar
  {:let {:keys [a b]}}
  (foo [_]
    (+ a b)))

(foo [:foo/bar {:a 1 :b 2}])
=> 3
```"
  [k & sys-impls]
  (check-warn-ns-name-mismatch k)
  (let [attr-map? (not (list? (first sys-impls)))
        attr-map  (if attr-map? (first sys-impls) {})
        sys-impls (if attr-map? (rest sys-impls) sys-impls)
        let-bindings (:let attr-map)
        attr-map (dissoc attr-map :let)]
    `(do
      (when ~attr-map?
        (defcomponent* ~k ~attr-map))
      #_(alter-meta! *ns* #(update % :doc str "\n* defcomponent `" ~k "`"))
      ~@(for [[sys & fn-body] sys-impls
              :let [sys-var (resolve sys)
                    sys-params (:params (meta sys-var))
                    fn-params (first fn-body)
                    fn-exprs (rest fn-body)]]
          (do
           (when-not sys-var
             (throw (IllegalArgumentException. (str sys " does not exist."))))
           (when-not (= (count sys-params) (count fn-params)) ; defmethods do not check this, that's why we check it here.
             (throw (IllegalArgumentException.
                     (str sys-var " requires " (count sys-params) " args: " sys-params "."
                          " Given " (count fn-params)  " args: " fn-params))))
           `(do
             (assert (keyword? ~k) (pr-str ~k))
             (alter-var-root #'component-attributes assoc-in [~k :params ~(name (symbol sys-var))] (quote ~fn-params))
             (when (get (methods @~sys-var) ~k)
               (println "WARNING: Overwriting defcomponent" ~k "on" ~sys-var))
             (defmethod ~sys ~k ~(symbol (str (name (symbol sys-var)) "." (name k)))
               [& params#]
               (let [~(if let-bindings let-bindings '_) (get (first params#) 1) ; get because maybe component is just [:foo] without v.
                     ~fn-params params#]
                 ~@fn-exprs)))))
      ~k)))
```

</details>
<details>
 <summary> <code>defcomponent*</code> Defines a component without systems methods, so only to set metadata. </summary> 

```clojure
(defn defcomponent*
  "Defines a component without systems methods, so only to set metadata."
  [k attr-map]
  (when (get component-attributes k)
    (println "WARNING: Overwriting defcomponent" k "attr-map"))
  (alter-var-root #'component-attributes assoc k attr-map))
```

</details>
<details>
 <summary> <code>defsystem</code> A system is a multimethod which takes a component `[k v]` and dispatches on k. </summary> 

```clojure
(defmacro defsystem
  "A system is a multimethod which takes a component `[k v]` and dispatches on k."
  [sys-name docstring params]
  (when (zero? (count params))
    (throw (IllegalArgumentException. "First argument needs to be component.")))
  (when-let [avar (resolve sys-name)]
    (println "WARNING: Overwriting defsystem:" avar))
  `(do
    (defmulti ~(vary-meta sys-name assoc :params (list 'quote params))
      ~(str "[[defsystem]] with params: `" params "` \n\n " docstring)
      (fn ~(symbol (str (name sys-name))) [[k# _#] & args#] k#))
    (alter-var-root #'defsystems assoc ~(str (ns-name *ns*) "/" sys-name) (var ~sys-name))
    (var ~sys-name)))
```

</details>
<details>
 <summary> <code>defsystems</code> Map of all systems as key of name-string to var. </summary> 

```clojure
(def defsystems "Map of all systems as key of name-string to var." {})
```

</details>

</details>

# ctx
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>->Counter</code> Positional factory function for class clojure.ctx.Counter. </summary> 

```clojure
(defrecord Counter [duration stop-time])
```

</details>
<details>
 <summary> <code>->Image</code> Positional factory function for class clojure.ctx.Image. </summary> 

```clojure
(defrecord Image [texture-region
                  pixel-dimensions
                  world-unit-dimensions
                  color])
```

</details>
<details>
 <summary> <code>->counter</code>  </summary> 

```clojure
(defn ->counter [ctx duration]
  {:pre [(>= duration 0)]}
  (->Counter duration (+ (elapsed-time ctx) duration)))
```

</details>
<details>
 <summary> <code>ActiveEntities</code>  </summary> 

```clojure
(defprotocol ActiveEntities
  (^{:metadoc/categories #{:cat/ctx}} active-entities [_]))
```

</details>
<details>
 <summary> <code>PRayCaster</code>  </summary> 

```clojure
(defprotocol PRayCaster
  (^{:metadoc/categories #{:cat/ctx}} ray-blocked? [ctx start target])
  (^{:metadoc/categories #{:cat/ctx}} path-blocked? [ctx start target path-w] "path-w in tiles. casts two rays."))
```

</details>
<details>
 <summary> <code>active-entities</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>all-entities</code>  </summary> 

```clojure
(defn all-entities
  {:metadoc/categories #{:cat/ctx}}
  [ctx]
  (vals (entities ctx)))
```

</details>
<details>
 <summary> <code>all-properties</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/ctx}} all-properties [{{:keys [db]} :context/properties :as ctx} type]
  (->> (vals db)
       (filter #(= type (->type %)))
       (map #(build ctx %))))
```

</details>
<details>
 <summary> <code>build-property</code>  </summary> 

```clojure
(defn build-property
  {:metadoc/categories #{:cat/ctx}}
  [{{:keys [db]} :context/properties :as ctx} id]
  (build ctx (safe-get db id)))
```

</details>
<details>
 <summary> <code>change-screen</code> Calls `screen-exit` on the current-screen (if there is one).
  Throws AssertionError when the context does not have a screen with screen-key.
  Calls `screen-enter` on the new screen and
  returns the context with current-screen set to new-screen. </summary> 

```clojure
(defn change-screen
  "Calls `screen-exit` on the current-screen (if there is one).
  Throws AssertionError when the context does not have a screen with screen-key.
  Calls `screen-enter` on the new screen and
  returns the context with current-screen set to new-screen."
  {:metadoc/categories #{:cat/ctx}
   :arglists '([ctx screen-key])}
  [{{:keys [current screens]} :context/screens :as context}
   new-screen-key]
  (when-let [screen-v (and current
                           (current screens))]
    (screen-exit [current screen-v] context))

  (let [screen-v (new-screen-key screens)
        _ (assert screen-v (str "Cannot find screen with key: " new-screen-key))
        new-context (assoc-in context [:context/screens :current] new-screen-key)]
    (screen-enter [new-screen-key screen-v] new-context)
    new-context))
```

</details>
<details>
 <summary> <code>create-vs</code> Creates a map for every component with map entries `[k (->mk [k v] ctx)]`. </summary> 

```clojure
(defn create-vs
  "Creates a map for every component with map entries `[k (->mk [k v] ctx)]`."
  [components ctx]
  (reduce (fn [m [k v]]
            (assoc m k (->mk [k v] ctx)))
          {}
          components))
```

</details>
<details>
 <summary> <code>ctx-time</code>  </summary> 

```clojure
(def ctx-time :context/time)
```

</details>
<details>
 <summary> <code>current-screen</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/ctx}} current-screen [{{:keys [current screens]} :context/screens}]
  [current (get screens current)])
```

</details>
<details>
 <summary> <code>current-screen-key</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/ctx}} current-screen-key [{{:keys [current]} :context/screens}]
  current)
```

</details>
<details>
 <summary> <code>delta-time</code> The game logic update delta-time. Different then delta-time-raw because it is bounded by a maximum value for entity movement speed. </summary> 

```clojure
(defn delta-time
  "The game logic update delta-time. Different then delta-time-raw because it is bounded by a maximum value for entity movement speed."
  [ctx]
  (:delta-time (ctx-time ctx)))
```

</details>
<details>
 <summary> <code>edn->image</code>  </summary> 

```clojure
(defn edn->image [{:keys [file sub-image-bounds]} ctx]
  (if sub-image-bounds
    (let [[sprite-x sprite-y] (take 2 sub-image-bounds)
          [tilew tileh]       (drop 2 sub-image-bounds)]
      (sprite ctx
              (sprite-sheet ctx file tilew tileh)
              [(int (/ sprite-x tilew))
               (int (/ sprite-y tileh))]))
    (->image ctx file)))
```

</details>
<details>
 <summary> <code>effect!</code>  </summary> 

```clojure
(defn effect!
  {:metadoc/categories #{:cat/ctx}}
  [ctx txs]
  (reduce (fn [ctx tx]
            (if (nil? tx)
              ctx
              (try
               (handle-tx! ctx tx)
               (catch Throwable t
                 (throw (ex-info "Error with transaction"
                                 {:tx tx #_(debug-print-tx tx)}
                                 t))))))
          ctx
          txs))
```

</details>
<details>
 <summary> <code>elapsed-time</code> The elapsed in-game-time (not counting when game is paused). </summary> 

```clojure
(defn elapsed-time ; world-time, not counting different screens or paused world....
  "The elapsed in-game-time (not counting when game is paused)."
  [ctx]
  (:elapsed (ctx-time ctx)))
```

</details>
<details>
 <summary> <code>finished-ratio</code>  </summary> 

```clojure
(defn finished-ratio [ctx {:keys [duration stop-time] :as counter}]
  {:post [(<= 0 % 1)]}
  (if (stopped? ctx counter)
    0
    ; min 1 because floating point math inaccuracies
    (min 1 (/ (- stop-time (elapsed-time ctx)) duration))))
```

</details>
<details>
 <summary> <code>get-entity</code> Mostly used for debugging, use an entity's atom for (probably) faster access in your logic. </summary> 

```clojure
(defn get-entity
  "Mostly used for debugging, use an entity's atom for (probably) faster access in your logic."
  {:metadoc/categories #{:cat/ctx}}
  [ctx uid]
  (get (entities ctx) uid))
```

</details>
<details>
 <summary> <code>gui-mouse-position</code>  </summary> 

```clojure
(defn gui-mouse-position    {:metadoc/categories #{:cat/ctx}} [ctx] (gui-mouse-position*             (gr ctx)))
```

</details>
<details>
 <summary> <code>gui-viewport-height</code>  </summary> 

```clojure
(defn gui-viewport-height   {:metadoc/categories #{:cat/ctx}} [ctx] (.getWorldHeight (gui-viewport   (gr ctx))))
```

</details>
<details>
 <summary> <code>gui-viewport-width</code>  </summary> 

```clojure
(defn gui-viewport-width    {:metadoc/categories #{:cat/ctx}} [ctx] (.getWorldWidth  (gui-viewport   (gr ctx))))
```

</details>
<details>
 <summary> <code>logic-frame</code> The game-logic frame number, starting with 1. (not counting when game is paused) </summary> 

```clojure
(defn logic-frame ; starting with 0 ... ? when not doing anything
  "The game-logic frame number, starting with 1. (not counting when game is paused)"
  [ctx]
  (:logic-frame (ctx-time ctx)))
```

</details>
<details>
 <summary> <code>map->Counter</code> Factory function for class clojure.ctx.Counter, taking a map of keywords to field values. </summary> 

```clojure
(defrecord Counter [duration stop-time])
```

</details>
<details>
 <summary> <code>map->Image</code> Factory function for class clojure.ctx.Image, taking a map of keywords to field values. </summary> 

```clojure
(defrecord Image [texture-region
                  pixel-dimensions
                  world-unit-dimensions
                  color])
```

</details>
<details>
 <summary> <code>mouseover-entity*</code>  </summary> 

```clojure
(defn mouseover-entity*
  {:metadoc/categories #{:cat/ctx}}
  [ctx]
  (when-let [entity (ctx-mouseover-entity ctx)]
    @entity))
```

</details>
<details>
 <summary> <code>path-blocked?</code> path-w in tiles. casts two rays. </summary> 

```clojure

```

</details>
<details>
 <summary> <code>play-sound!</code> Sound is already loaded from file, this will perform only a lookup for the sound and play it.
Returns ctx. </summary> 

```clojure
(defn play-sound!
  "Sound is already loaded from file, this will perform only a lookup for the sound and play it.
Returns ctx."
  {:metadoc/categories #{:cat/ctx}}
  [ctx file]
  (.play ^Sound (get-asset ctx file))
  ctx)
```

</details>
<details>
 <summary> <code>point->entities</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>ray-blocked?</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>render-gui-view</code> render-fn is a function of param 'g', graphics context. </summary> 

```clojure
(defn render-gui-view
  "render-fn is a function of param 'g', graphics context."
  {:metadoc/categories #{:cat/ctx}}
  [ctx render-fn]
  (render-view ctx :gui-view render-fn))
```

</details>
<details>
 <summary> <code>render-world-view</code> render-fn is a function of param 'g', graphics context. </summary> 

```clojure
(defn render-world-view
  "render-fn is a function of param 'g', graphics context."
  {:metadoc/categories #{:cat/ctx}}
  [ctx render-fn]
  (render-view ctx :world-view render-fn))
```

</details>
<details>
 <summary> <code>reset</code>  </summary> 

```clojure
(defn reset [ctx {:keys [duration] :as counter}]
  (assoc counter :stop-time (+ (elapsed-time ctx) duration)))
```

</details>
<details>
 <summary> <code>stopped?</code>  </summary> 

```clojure
(defn stopped? [ctx {:keys [stop-time]}]
  (>= (elapsed-time ctx) stop-time))
```

</details>
<details>
 <summary> <code>vimstuff</code>  </summary> 

```clojure
(defn vimstuff []
  (spit "vimstuff"
        (apply str
               (remove #{"defcomponent" "defsystem"}
                       (interpose " , " (map str (keys
                                                  (remove (fn [[k v]]
                                                            (instance? java.lang.Class @v))
                                                          (ns-publics *ns*)))))))))
```

</details>
<details>
 <summary> <code>world-camera</code>  </summary> 

```clojure
(defn world-camera          {:metadoc/categories #{:cat/ctx}} [ctx] (.getCamera      (world-viewport (gr ctx))))
```

</details>
<details>
 <summary> <code>world-mouse-position</code>  </summary> 

```clojure
(defn world-mouse-position  {:metadoc/categories #{:cat/ctx}} [ctx] (world-mouse-position*           (gr ctx)))
```

</details>
<details>
 <summary> <code>world-viewport-height</code>  </summary> 

```clojure
(defn world-viewport-height {:metadoc/categories #{:cat/ctx}} [ctx] (.getWorldHeight (world-viewport (gr ctx))))
```

</details>
<details>
 <summary> <code>world-viewport-width</code>  </summary> 

```clojure
(defn world-viewport-width  {:metadoc/categories #{:cat/ctx}} [ctx] (.getWorldWidth  (world-viewport (gr ctx))))
```

</details>

</details>

# entity
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>->modified-value</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>can-pickup-item?</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>collides?</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/entity}} collides? [entity* other-entity*]
  (shape-collides? entity* other-entity*))
```

</details>
<details>
 <summary> <code>direction</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/entity}} direction [entity* other-entity*]
  (v-direction (:position entity*) (:position other-entity*)))
```

</details>
<details>
 <summary> <code>enemy-faction</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/entity}} enemy-faction [{:keys [entity/faction]}]
  (case faction
    :evil :good
    :good :evil))
```

</details>
<details>
 <summary> <code>entity-stat</code> Calculating value of the stat w. modifiers </summary> 

```clojure

```

</details>
<details>
 <summary> <code>entity-state</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>entity-tile</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/entity}} entity-tile [entity*]
  (->tile (:position entity*)))
```

</details>
<details>
 <summary> <code>friendly-faction</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/entity}} friendly-faction [{:keys [entity/faction]}]
  faction)
```

</details>
<details>
 <summary> <code>line-of-sight?</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/entity}} line-of-sight? [context source* target*]
  (and (or (not (:entity/player? source*))
           (on-screen? target* context))
       (not (and los-checks?
                 (ray-blocked? context (:position source*) (:position target*))))))
```

</details>
<details>
 <summary> <code>state-obj</code>  </summary> 

```clojure

```

</details>

</details>

# g
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>->Graphics</code> Positional factory function for class clojure.ctx.Graphics. </summary> 

```clojure
(defrecord Graphics [batch
                     shape-drawer
                     gui-view
                     world-view
                     default-font
                     unit-scale
                     cursors])
```

</details>
<details>
 <summary> <code>->color</code>  </summary> 

```clojure
(defn ->color
  ([r g b]
   (->color r g b 1))
  ([r g b a]
   (Color. (float r) (float g) (float b) (float a))))
```

</details>
<details>
 <summary> <code>->image</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} ->image [{g :context/graphics :as ctx} file]
  (->image* g (->texture-region (texture ctx file))))
```

</details>
<details>
 <summary> <code>->info-text</code> Recursively generates info-text via [[info-text]]. </summary> 

```clojure
(defn ->info-text
  "Recursively generates info-text via [[info-text]]."
  [components ctx]
  (->> components
       sort-k-order
       (keep (fn [{v 1 :as component}]
               (str (try (info-text component (assoc ctx :info-text/entity* components))
                         (catch Throwable t
                           ; calling from property-editor where entity components
                           ; have a different data schema than after ->mk
                           ; and info-text might break
                           (pr-str component)))
                    (when (map? v)
                      (str "\n" (->info-text v ctx))))))
       (str/join "\n")
       remove-newlines))
```

</details>
<details>
 <summary> <code>->texture-region</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} ->texture-region
  ([^Texture tex]
   (TextureRegion. tex))

  ([^TextureRegion texture-region [x y w h]]
   (TextureRegion. texture-region (int x) (int y) (int w) (int h))))
```

</details>
<details>
 <summary> <code>ImageDraw</code>  </summary> 

```clojure
(defprotocol ImageDraw
  (draw-image [_ image position])
  (draw-centered-image [_ image position])
  (draw-rotated-centered-image [_ image rotation position]))
```

</details>
<details>
 <summary> <code>PShapeDrawer</code>  </summary> 

```clojure
(defprotocol PShapeDrawer
  (draw-ellipse [_ position radius-x radius-y color])
  (draw-filled-ellipse [_ position radius-x radius-y color])
  (draw-circle [_ position radius color])
  (draw-filled-circle [_ position radius color])
  (draw-arc [_ center-position radius start-angle degree color])
  (draw-sector [_ center-position radius start-angle degree color])
  (draw-rectangle [_ x y w h color])
  (draw-filled-rectangle [_ x y w h color])
  (draw-line [_ start-position end-position color])
  (draw-grid [drawer leftx bottomy gridw gridh cellw cellh color])
  (with-shape-line-width [_ width draw-fn]))
```

</details>
<details>
 <summary> <code>TextDrawer</code>  </summary> 

```clojure
(defprotocol TextDrawer
  (draw-text [_ {:keys [x y text font h-align up? scale]}]
             "font, h-align, up? and scale are optional.
             h-align one of: :center, :left, :right. Default :center.
             up? renders the font over y, otherwise under.
             scale will multiply the drawn text size with the scale."))
```

</details>
<details>
 <summary> <code>WorldView</code>  </summary> 

```clojure
(defprotocol WorldView
  (pixels->world-units [_ pixels])
  (world-unit-scale [_]))
```

</details>
<details>
 <summary> <code>calculate-zoom</code> calculates the zoom value for camera to see all the 4 points. </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} calculate-zoom
  "calculates the zoom value for camera to see all the 4 points."
  [^Camera camera & {:keys [left top right bottom]}]
  (let [viewport-width  (.viewportWidth  camera)
        viewport-height (.viewportHeight camera)
        [px py] (camera-position camera)
        px (float px)
        py (float py)
        leftx (float (left 0))
        rightx (float (right 0))
        x-diff (max (- px leftx) (- rightx px))
        topy (float (top 1))
        bottomy (float (bottom 1))
        y-diff (max (- topy py) (- py bottomy))
        vp-ratio-w (/ (* x-diff 2) viewport-width)
        vp-ratio-h (/ (* y-diff 2) viewport-height)
        new-zoom (max vp-ratio-w vp-ratio-h)]
    new-zoom))
```

</details>
<details>
 <summary> <code>camera-position</code> Returns camera position as [x y] vector. </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} camera-position
  "Returns camera position as [x y] vector."
  [^Camera camera]
  [(.x (.position camera))
   (.y (.position camera))])
```

</details>
<details>
 <summary> <code>camera-set-position!</code> Sets x and y and calls update on the camera. </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} camera-set-position!
  "Sets x and y and calls update on the camera."
  [^Camera camera [x y]]
  (set! (.x (.position camera)) (float x))
  (set! (.y (.position camera)) (float y))
  (.update camera))
```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.assets.AssetManager$ILookup$a65747ce</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>color-black</code>  </summary> 

```clojure
(def color-black Color/BLACK)
```

</details>
<details>
 <summary> <code>color-white</code>  </summary> 

```clojure
(def color-white Color/WHITE)
```

</details>
<details>
 <summary> <code>ctx-assets</code>  </summary> 

```clojure
(def ctx-assets :context/assets)
```

</details>
<details>
 <summary> <code>draw-arc</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-centered-image</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-circle</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-ellipse</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-filled-circle</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-filled-ellipse</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-filled-rectangle</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-grid</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-image</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-line</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-rectangle</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-rotated-centered-image</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-sector</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-text</code> font, h-align, up? and scale are optional.
             h-align one of: :center, :left, :right. Default :center.
             up? renders the font over y, otherwise under.
             scale will multiply the drawn text size with the scale. </summary> 

```clojure

```

</details>
<details>
 <summary> <code>frustum</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} frustum [^Camera camera]
  (let [frustum-points (for [^Vector3 point (take 4 (.planePoints (.frustum camera)))
                             :let [x (.x point)
                                   y (.y point)]]
                         [x y])
        left-x   (apply min (map first  frustum-points))
        right-x  (apply max (map first  frustum-points))
        bottom-y (apply min (map second frustum-points))
        top-y    (apply max (map second frustum-points))]
    [left-x right-x bottom-y top-y]))
```

</details>
<details>
 <summary> <code>map->Graphics</code> Factory function for class clojure.ctx.Graphics, taking a map of keywords to field values. </summary> 

```clojure
(defrecord Graphics [batch
                     shape-drawer
                     gui-view
                     world-view
                     default-font
                     unit-scale
                     cursors])
```

</details>
<details>
 <summary> <code>pixels->world-units</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>reset-zoom!</code> Sets the zoom value to 1. </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} reset-zoom!
  "Sets the zoom value to 1."
  [camera]
  (set-zoom! camera 1))
```

</details>
<details>
 <summary> <code>set-cursor!</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} set-cursor! [{g :context/graphics} cursor-key]
  (.setCursor gdx-graphics (safe-get (:cursors g) cursor-key)))
```

</details>
<details>
 <summary> <code>set-zoom!</code> Sets the zoom value and updates. </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} set-zoom!
  "Sets the zoom value and updates."
  [^OrthographicCamera camera amount]
  (set! (.zoom camera) amount)
  (.update camera))
```

</details>
<details>
 <summary> <code>sprite</code> x,y index starting top-left </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} sprite
  "x,y index starting top-left"
  [ctx {:keys [image tilew tileh]} [x y]]
  (sub-image ctx image [(* x tilew) (* y tileh) tilew tileh]))
```

</details>
<details>
 <summary> <code>sprite-sheet</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} sprite-sheet [ctx file tilew tileh]
  {:image (->image ctx file)
   :tilew tilew
   :tileh tileh})
```

</details>
<details>
 <summary> <code>sub-image</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} sub-image [{g :context/graphics} {:keys [texture-region]} bounds]
  (->image* g (->texture-region texture-region bounds)))
```

</details>
<details>
 <summary> <code>texture</code> Is already cached and loaded. </summary> 

```clojure
(defn texture
  "Is already cached and loaded."
  {:metadoc/categories #{:cat/g}}
  [ctx file]
  (get-asset ctx file))
```

</details>
<details>
 <summary> <code>visible-tiles</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} visible-tiles [camera]
  (let [[left-x right-x bottom-y top-y] (frustum camera)]
    (for  [x (range (int left-x)   (int right-x))
           y (range (int bottom-y) (+ 2 (int top-y)))]
      [x y])))
```

</details>
<details>
 <summary> <code>with-shape-line-width</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>world-unit-scale</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>zoom</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/g}} zoom [^OrthographicCamera camera]
  (.zoom camera))
```

</details>

</details>

# gdx
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>dispose</code>  </summary> 

```clojure
(defn dispose {:metadoc/categories #{:cat/gdx}} [obj] (Disposable/.dispose obj))
```

</details>

</details>

# geom
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>circle->outer-rectangle</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} circle->outer-rectangle [{[x y] :position :keys [radius] :as circle}]
  {:pre [(circle? circle)]}
  (let [radius (float radius)
        size (* radius 2)]
    {:left-bottom [(- (float x) radius)
                   (- (float y) radius)]
     :width  size
     :height size}))
```

</details>
<details>
 <summary> <code>fast-ray-blocked?</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>point-in-rect?</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} point-in-rect? [point rectangle]
  (rect-contains? (m->shape rectangle) point))
```

</details>
<details>
 <summary> <code>shape-collides?</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} shape-collides? [a b]
  (overlaps? (m->shape a) (m->shape b)))
```

</details>
<details>
 <summary> <code>v-add</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-add       [v1 v2]  (->p (.add ^Vector2 (->v v1) ^Vector2 (->v v2))))
```

</details>
<details>
 <summary> <code>v-direction</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-direction [[sx sy] [tx ty]]
  (v-normalise [(- (float tx) (float sx))
                (- (float ty) (float sy))]))
```

</details>
<details>
 <summary> <code>v-distance</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-distance  [v1 v2]  (.dst ^Vector2 (->v v1) ^Vector2 (->v v2)))
```

</details>
<details>
 <summary> <code>v-get-angle-from-vector</code> converts theta of Vector2 to angle from top (top is 0 degree, moving left is 90 degree etc.), ->counterclockwise </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-get-angle-from-vector
  "converts theta of Vector2 to angle from top (top is 0 degree, moving left is 90 degree etc.), ->counterclockwise"
  [v]
  (.angleDeg (->v v) (Vector2. 0 1)))
```

</details>
<details>
 <summary> <code>v-get-normal-vectors</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-get-normal-vectors [[x y]]
  [[(- (float y))         x]
   [          y (- (float x))]])
```

</details>
<details>
 <summary> <code>v-length</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-length    [v]      (.len ^Vector2 (->v v)))
```

</details>
<details>
 <summary> <code>v-normalise</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-normalise [v]      (->p (.nor ^Vector2 (->v v))))
```

</details>
<details>
 <summary> <code>v-normalised?</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-normalised? [v]
  ; Returns true if a is nearly equal to b.
  (MathUtils/isEqual 1 (v-length v)))
```

</details>
<details>
 <summary> <code>v-scale</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/geom}} v-scale     [v n]    (->p (.scl ^Vector2 (->v v) (float n))))
```

</details>

</details>

# input
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>button-just-pressed?</code> :left, :right, :middle, :back or :forward. </summary> 

```clojure
(defn button-just-pressed?
  ":left, :right, :middle, :back or :forward."
  [b]
  (.isButtonJustPressed Gdx/input (->gdx-input-button b)))
```

</details>
<details>
 <summary> <code>key-just-pressed?</code> See [[key-pressed?]]. </summary> 

```clojure
(defn key-just-pressed?
  "See [[key-pressed?]]."
  [k]
  (.isKeyJustPressed Gdx/input (->gdx-input-key k)))
```

</details>
<details>
 <summary> <code>key-pressed?</code> For options see [libgdx Input$Keys docs](https://javadoc.io/doc/com.badlogicgames.gdx/gdx/latest/com/badlogic/gdx/Input.Keys.html).
  Keys are upper-cased and dashes replaced by underscores.
  For example Input$Keys/ALT_LEFT can be used with :alt-left.
  Numbers via :num-3, etc. </summary> 

```clojure
(defn key-pressed?
  "For options see [libgdx Input$Keys docs](https://javadoc.io/doc/com.badlogicgames.gdx/gdx/latest/com/badlogic/gdx/Input.Keys.html).
  Keys are upper-cased and dashes replaced by underscores.
  For example Input$Keys/ALT_LEFT can be used with :alt-left.
  Numbers via :num-3, etc."
  [k]
  (.isKeyPressed Gdx/input (->gdx-input-key k)))
```

</details>

</details>

# libgdx
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>gdx-graphics</code>  </summary> 

```clojure
(declare ^{:tag com.badlogic.gdx.Graphics} gdx-graphics)
```

</details>

</details>

# nil
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>->Context</code> Positional factory function for class clojure.ctx.Context. </summary> 

```clojure
(defrecord Context [])
```

</details>
<details>
 <summary> <code>->Entity</code> Positional factory function for class clojure.ctx.Entity. </summary> 

```clojure
(defrecord Entity [position
                   left-bottom
                   width
                   height
                   half-width
                   half-height
                   radius
                   collides?
                   z-order
                   rotation-angle])
```

</details>
<details>
 <summary> <code>->ImmutableAnimation</code> Positional factory function for class clojure.ctx.ImmutableAnimation. </summary> 

```clojure
(defrecord ImmutableAnimation [frames frame-duration looping? cnt maxcnt]
  Animation
  (anim-tick [this delta]
    (let [maxcnt (float maxcnt)
          newcnt (+ (float cnt) (float delta))]
      (assoc this :cnt (cond (< newcnt maxcnt) newcnt
                             looping? (min maxcnt (- newcnt maxcnt))
                             :else maxcnt))))

  (restart [this]
    (assoc this :cnt 0))

  (anim-stopped? [_]
    (and (not looping?) (>= cnt maxcnt)))

  (current-frame [this]
    (frames (min (int (/ (float cnt) (float frame-duration)))
                 (dec (count frames))))))
```

</details>
<details>
 <summary> <code>->actor</code> [com.badlogic.gdx.scenes.scene2d.Actor](https://javadoc.io/doc/com.badlogicgames.gdx/gdx/latest/com/badlogic/gdx/scenes/scene2d/Actor.html) </summary> 

```clojure
(defn ->actor
  "[com.badlogic.gdx.scenes.scene2d.Actor](https://javadoc.io/doc/com.badlogicgames.gdx/gdx/latest/com/badlogic/gdx/scenes/scene2d/Actor.html)"
  [{:keys [draw act]}]
  (proxy [Actor] []
    (draw [_batch _parent-alpha]
      (when draw
        (let [ctx @app-state
              g (assoc (:context/graphics ctx) :unit-scale 1)]
          (draw g ctx))))
    (act [_delta]
      (when act
        (act @app-state)))))
```

</details>
<details>
 <summary> <code>->background-image</code>  </summary> 

```clojure
(defn ->background-image [ctx]
  (->image-widget (->image ctx image-file)
                  {:fill-parent? true
                   :scaling :fill
                   :align :center}))
```

</details>
<details>
 <summary> <code>->button-group</code> https://javadoc.io/doc/com.badlogicgames.gdx/gdx/latest/com/badlogic/gdx/scenes/scene2d/ui/ButtonGroup.html </summary> 

```clojure
(defn ->button-group
  "https://javadoc.io/doc/com.badlogicgames.gdx/gdx/latest/com/badlogic/gdx/scenes/scene2d/ui/ButtonGroup.html"
  [{:keys [max-check-count min-check-count]}]
  (let [button-group (ButtonGroup.)]
    (.setMaxCheckCount button-group max-check-count)
    (.setMinCheckCount button-group min-check-count)
    button-group))
```

</details>
<details>
 <summary> <code>->check-box</code> on-clicked is a fn of one arg, taking the current isChecked state
  [com.kotcrab.vis.ui.widget.VisCheckBox](https://www.javadoc.io/static/com.kotcrab.vis/vis-ui/1.5.3/com/kotcrab/vis/ui/widget/VisCheckBox.html) </summary> 

```clojure
(defn ->check-box
  "on-clicked is a fn of one arg, taking the current isChecked state
  [com.kotcrab.vis.ui.widget.VisCheckBox](https://www.javadoc.io/static/com.kotcrab.vis/vis-ui/1.5.3/com/kotcrab/vis/ui/widget/VisCheckBox.html)"
  [text on-clicked checked?]
  (let [^Button button (VisCheckBox. ^String text)]
    (.setChecked button checked?)
    (.addListener button
                  (proxy [ChangeListener] []
                    (changed [event ^Button actor]
                      (on-clicked (.isChecked actor)))))
    button))
```

</details>
<details>
 <summary> <code>->code-block</code>  </summary> 

```clojure
(defn ->code-block [code]
  (str "```clojure\n" code "\n```"))
```

</details>
<details>
 <summary> <code>->details</code>  </summary> 

```clojure
(defn ->details [summary details]
  (str "<details>\n <summary> " summary " </summary> \n\n" details "\n\n</details>"))
```

</details>
<details>
 <summary> <code>->group</code>  </summary> 

```clojure
(defn ->group [{:keys [actors] :as opts}]
  (let [group (proxy-ILookup Group [])]
    (run! #(add-actor! group %) actors)
    (set-opts group opts)))
```

</details>
<details>
 <summary> <code>->horizontal-group</code>  </summary> 

```clojure
(defn ->horizontal-group [{:keys [space pad]}]
  (let [group (proxy-ILookup HorizontalGroup [])]
    (when space (.space group (float space)))
    (when pad   (.pad   group (float pad)))
    group))
```

</details>
<details>
 <summary> <code>->horizontal-separator-cell</code>  </summary> 

```clojure
(defn ->horizontal-separator-cell [colspan]
  {:actor (Separator. "default")
   :pad-top 2
   :pad-bottom 2
   :colspan colspan
   :fill-x? true
   :expand-x? true})
```

</details>
<details>
 <summary> <code>->image-button</code>  </summary> 

```clojure
(defn ->image-button
  ([image on-clicked]
   (->image-button image on-clicked {}))

  ([image on-clicked {:keys [scale]}]
   (let [drawable (TextureRegionDrawable. ^TextureRegion (:texture-region image))
         button (VisImageButton. drawable)]
     (when scale
       (let [[w h] (:pixel-dimensions image)]
         (.setMinSize drawable (float (* scale w)) (float (* scale h)))))
     (.addListener button (->change-listener on-clicked))
     button)))
```

</details>
<details>
 <summary> <code>->image-widget</code> Takes either an image or drawable. Opts are :scaling, :align and actor opts. </summary> 

```clojure
(defn ->image-widget
  "Takes either an image or drawable. Opts are :scaling, :align and actor opts."
  [object {:keys [scaling align fill-parent?] :as opts}]
  (-> (let [^com.badlogic.gdx.scenes.scene2d.ui.Image image (->vis-image object)]
        (when (= :center align) (.setAlign image Align/center))
        (when (= :fill scaling) (.setScaling image Scaling/fill))
        (when fill-parent? (.setFillParent image true))
        image)
      (set-opts opts)))
```

</details>
<details>
 <summary> <code>->label</code>  </summary> 

```clojure
(defn ->label ^VisLabel [text]
  (VisLabel. ^CharSequence text))
```

</details>
<details>
 <summary> <code>->schema</code>  </summary> 

```clojure
(defn ->schema [property]
  (-> property
      ->type
      data-component
      (get 1)
      :schema
      m/schema))
```

</details>
<details>
 <summary> <code>->scroll-pane</code>  </summary> 

```clojure
(defn ->scroll-pane [actor]
  (let [scroll-pane (VisScrollPane. actor)]
    (.setFlickScroll scroll-pane false)
    (.setFadeScrollBars scroll-pane false)
    scroll-pane))
```

</details>
<details>
 <summary> <code>->scroll-pane-cell</code>  </summary> 

```clojure
(defn ->scroll-pane-cell [ctx rows]
  (let [table (->table {:rows rows
                        :cell-defaults {:pad 1}
                        :pack? true})
        scroll-pane (->scroll-pane table)]
    {:actor scroll-pane
     :width (- (gui-viewport-width ctx) 600) ;(+ (actor/width table) 200)
     :height (- (gui-viewport-height ctx) 100)}))
```

</details>
<details>
 <summary> <code>->select-box</code>  </summary> 

```clojure
(defn ->select-box [{:keys [items selected]}]
  (doto (VisSelectBox.)
    (.setItems (into-array items))
    (.setSelected selected)))
```

</details>
<details>
 <summary> <code>->split-pane</code>  </summary> 

```clojure
(defn ->split-pane [{:keys [^Actor first-widget
                            ^Actor second-widget
                            ^Boolean vertical?] :as opts}]
  (-> (VisSplitPane. first-widget second-widget vertical?)
      (set-actor-opts opts)))
```

</details>
<details>
 <summary> <code>->stack</code>  </summary> 

```clojure
(defn ->stack [actors]
  (proxy-ILookup Stack [(into-array Actor actors)]))
```

</details>
<details>
 <summary> <code>->stage</code> Stage implements clojure.lang.ILookup (get) on actor id. </summary> 

```clojure
(defn ->stage
  "Stage implements clojure.lang.ILookup (get) on actor id."
  [{{:keys [gui-view batch]} :context/graphics} actors]
  (let [stage (->stage* (:viewport gui-view) batch)]
    (run! #(.addActor stage %) actors)
    stage))
```

</details>
<details>
 <summary> <code>->table</code>  </summary> 

```clojure
(defn ->table ^Table [opts]
  (-> (proxy-ILookup VisTable [])
      (set-opts opts)))
```

</details>
<details>
 <summary> <code>->text-button</code>  </summary> 

```clojure
(defn ->text-button [text on-clicked]
  (let [button (VisTextButton. ^String text)]
    (.addListener button (->change-listener on-clicked))
    button))
```

</details>
<details>
 <summary> <code>->text-field</code>  </summary> 

```clojure
(defn ->text-field [^String text opts]
  (-> (VisTextField. text)
      (set-opts opts)))
```

</details>
<details>
 <summary> <code>->texture-region-drawable</code>  </summary> 

```clojure
(defn ->texture-region-drawable [^TextureRegion texture-region]
  (TextureRegionDrawable. texture-region))
```

</details>
<details>
 <summary> <code>->vertical-group</code>  </summary> 

```clojure
(defn ->vertical-group [actors]
  (let [group (proxy-ILookup VerticalGroup [])]
    (run! #(add-actor! group %) actors)
    group))
```

</details>
<details>
 <summary> <code>->vertical-separator-cell</code>  </summary> 

```clojure
(defn ->vertical-separator-cell []
  {:actor (Separator. "vertical")
   :pad-top 2
   :pad-bottom 2
   :fill-y? true
   :expand-y? true})
```

</details>
<details>
 <summary> <code>->widget</code>  </summary> 

```clojure
(defmulti ->widget      (fn [[k _] _v _ctx] (k->widget k)))
```

</details>
<details>
 <summary> <code>->window</code>  </summary> 

```clojure
(defn ->window ^VisWindow [{:keys [title modal? close-button? center? close-on-escape?] :as opts}]
  (-> (let [window (doto (proxy-ILookup VisWindow [^String title true]) ; true = showWindowBorder
                     (.setModal (boolean modal?)))]
        (when close-button?    (.addCloseButton window))
        (when center?          (.centerWindow   window))
        (when close-on-escape? (.closeOnEscape  window))
        window)
      (set-opts opts)))
```

</details>
<details>
 <summary> <code>Animation</code>  </summary> 

```clojure
(defprotocol Animation
  (^:private anim-tick [_ delta])
  (^:private restart [_])
  (^:private anim-stopped? [_])
  (^:private current-frame [_]))
```

</details>
<details>
 <summary> <code>Inventory</code>  </summary> 

```clojure
(defprotocol Inventory
  (^{:metadoc/categories #{:cat/entity}} can-pickup-item? [_ item]))
```

</details>
<details>
 <summary> <code>Modifiers</code>  </summary> 

```clojure
(defprotocol Modifiers
  (^{:metadoc/categories #{:cat/entity}} ->modified-value [_ modifier-k base-value]))
```

</details>
<details>
 <summary> <code>Player</code>  </summary> 

```clojure
(defprotocol Player
  (^{:metadoc/categories #{:cat/player}} player-entity [ctx])
  (^{:metadoc/categories #{:cat/player}} player-entity* [ctx])
  (^{:metadoc/categories #{:cat/player}} player-update-state      [ctx])
  (^{:metadoc/categories #{:cat/player}} player-state-pause-game? [ctx])
  (^{:metadoc/categories #{:cat/player}} player-clicked-inventory [ctx cell])
  (^{:metadoc/categories #{:cat/player}} player-clicked-skillmenu [ctx skill]))
```

</details>
<details>
 <summary> <code>State</code>  </summary> 

```clojure
(defprotocol State
  (^{:metadoc/categories #{:cat/entity}} entity-state [_])
  (^{:metadoc/categories #{:cat/entity}} state-obj [_]))
```

</details>
<details>
 <summary> <code>Stats</code>  </summary> 

```clojure
(defprotocol Stats
  (^{:metadoc/categories #{:cat/entity}} entity-stat [_ stat] "Calculating value of the stat w. modifiers"))
```

</details>
<details>
 <summary> <code>add-rows!</code> rows is a seq of seqs of columns.
  Elements are actors or nil (for just adding empty cells ) or a map of
  {:actor :expand? :bottom?  :colspan int :pad :pad-bottom}. Only :actor is required. </summary> 

```clojure
(defn add-rows!
  "rows is a seq of seqs of columns.
  Elements are actors or nil (for just adding empty cells ) or a map of
  {:actor :expand? :bottom?  :colspan int :pad :pad-bottom}. Only :actor is required."
  [^Table table rows]
  (doseq [row rows]
    (doseq [props-or-actor row]
      (cond
       (map? props-or-actor) (-> (.add table ^Actor (:actor props-or-actor))
                                 (set-cell-opts (dissoc props-or-actor :actor)))
       :else (.add table ^Actor props-or-actor)))
    (.row table))
  table)
```

</details>
<details>
 <summary> <code>button?</code> Returns true if the actor or its parent is a button. </summary> 

```clojure
(defn button?
  "Returns true if the actor or its parent is a button."
  [actor]
  (or (button-class? actor)
      (and (parent actor)
           (button-class? (parent actor)))))
```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.ApplicationAdapter$ff19274a</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.scenes.scene2d.Actor$ff19274a</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.scenes.scene2d.Group$ILookup$a65747ce</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.scenes.scene2d.InputListener$ff19274a</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.scenes.scene2d.Stage$ILookup$a65747ce</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.scenes.scene2d.ui.HorizontalGroup$ILookup$a65747ce</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.scenes.scene2d.ui.Stack$ILookup$a65747ce</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.scenes.scene2d.ui.VerticalGroup$ILookup$a65747ce</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.badlogic.gdx.scenes.scene2d.utils.ChangeListener$ff19274a</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.kotcrab.vis.ui.widget.VisTable$ILookup$a65747ce</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.kotcrab.vis.ui.widget.VisWindow$ILookup$a65747ce</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.kotcrab.vis.ui.widget.tabbedpane.Tab$ff19274a</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.kotcrab.vis.ui.widget.tabbedpane.TabbedPaneAdapter$ff19274a</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>create-into</code> For every component `[k v]`  `(->mk [k v] ctx)` is non-nil
  or false, assoc's at ctx k v </summary> 

```clojure
(defn create-into
  "For every component `[k v]`  `(->mk [k v] ctx)` is non-nil
  or false, assoc's at ctx k v"
  [ctx components]
  (assert (map? ctx))
  (reduce (fn [ctx [k v]]
            (if-let [v (->mk [k v] ctx)]
              (assoc ctx k v)
              ctx))
          ctx
          components))
```

</details>
<details>
 <summary> <code>edn->value</code>  </summary> 

```clojure
(defmulti edn->value (fn [data v ctx] (if data (data 0))))
```

</details>
<details>
 <summary> <code>error-window!</code>  </summary> 

```clojure
(defn error-window! [ctx throwable]
  (binding [*print-level* 5]
    (pretty-pst throwable 24))
  (stage-add! ctx (->window {:title "Error"
                             :rows [[(->label (binding [*print-level* 3]
                                                (with-err-str
                                                  (clojure.repl/pst throwable))))]]
                             :modal? true
                             :close-button? true
                             :close-on-escape? true
                             :center? true
                             :pack? true})))
```

</details>
<details>
 <summary> <code>hpbar-height-px</code>  </summary> 

```clojure
(def hpbar-height-px 5)
```

</details>
<details>
 <summary> <code>map->Context</code> Factory function for class clojure.ctx.Context, taking a map of keywords to field values. </summary> 

```clojure
(defrecord Context [])
```

</details>
<details>
 <summary> <code>map->Entity</code> Factory function for class clojure.ctx.Entity, taking a map of keywords to field values. </summary> 

```clojure
(defrecord Entity [position
                   left-bottom
                   width
                   height
                   half-width
                   half-height
                   radius
                   collides?
                   z-order
                   rotation-angle])
```

</details>
<details>
 <summary> <code>map->ImmutableAnimation</code> Factory function for class clojure.ctx.ImmutableAnimation, taking a map of keywords to field values. </summary> 

```clojure
(defrecord ImmutableAnimation [frames frame-duration looping? cnt maxcnt]
  Animation
  (anim-tick [this delta]
    (let [maxcnt (float maxcnt)
          newcnt (+ (float cnt) (float delta))]
      (assoc this :cnt (cond (< newcnt maxcnt) newcnt
                             looping? (min maxcnt (- newcnt maxcnt))
                             :else maxcnt))))

  (restart [this]
    (assoc this :cnt 0))

  (anim-stopped? [_]
    (and (not looping?) (>= cnt maxcnt)))

  (current-frame [this]
    (frames (min (int (/ (float cnt) (float frame-duration)))
                 (dec (count frames))))))
```

</details>
<details>
 <summary> <code>max-delta-time</code>  </summary> 

```clojure
(def max-delta-time 0.04)
```

</details>
<details>
 <summary> <code>mouse-on-actor?</code>  </summary> 

```clojure
(defn mouse-on-actor? [context]
  (let [[x y] (gui-mouse-position context)
        touchable? true]
    (.hit (stage-get context) x y touchable?)))
```

</details>
<details>
 <summary> <code>movement-speed-schema</code>  </summary> 

```clojure
(def movement-speed-schema (m/schema [:and number? [:>= 0] [:<= max-speed]]))
```

</details>
<details>
 <summary> <code>op-info-text</code>  </summary> 

```clojure
(defn op-info-text [{value 1 :as operation}]
  (str (+? value) (op-value-text operation)))
```

</details>
<details>
 <summary> <code>prop->image</code>  </summary> 

```clojure
(defn prop->image [{:keys [entity/image entity/animation]}]
  (or image
      (first (:frames animation))))
```

</details>
<details>
 <summary> <code>remove-destroyed-entities!</code> Calls destroy on all entities which are marked with ':e/destroy' </summary> 

```clojure
(defn remove-destroyed-entities!
  "Calls destroy on all entities which are marked with ':e/destroy'"
  [ctx]
  (for [entity (filter (comp :entity/destroyed? deref) (all-entities ctx))
        component @entity]
    (fn [ctx]
      (destroy component entity ctx))))
```

</details>
<details>
 <summary> <code>render-entities!</code> Draws entities* in the correct z-order and in the order of render-systems for each z-order. </summary> 

```clojure
(defn render-entities!
  "Draws entities* in the correct z-order and in the order of render-systems for each z-order."
  [ctx g entities*]
  (let [player-entity* (player-entity* ctx)]
    (doseq [[z-order entities*] (sort-by-order (group-by :z-order entities*)
                                               first
                                               render-order)
            system render-systems
            entity* entities*
            :when (or (= z-order :z-order/effect)
                      (line-of-sight? ctx player-entity* entity*))]
      (render-entity* system entity* g ctx))))
```

</details>
<details>
 <summary> <code>set-cell-opts</code>  </summary> 

```clojure
(defn set-cell-opts [^Cell cell opts]
  (doseq [[option arg] opts]
    (case option
      :fill-x?    (.fillX     cell)
      :fill-y?    (.fillY     cell)
      :expand?    (.expand    cell)
      :expand-x?  (.expandX   cell)
      :expand-y?  (.expandY   cell)
      :bottom?    (.bottom    cell)
      :colspan    (.colspan   cell (int arg))
      :pad        (.pad       cell (float arg))
      :pad-top    (.padTop    cell (float arg))
      :pad-bottom (.padBottom cell (float arg))
      :width      (.width     cell (float arg))
      :height     (.height    cell (float arg))
      :right?     (.right     cell)
      :left?      (.left      cell))))
```

</details>
<details>
 <summary> <code>set-table-opts</code>  </summary> 

```clojure
(defn set-table-opts [^Table table {:keys [rows cell-defaults]}]
  (set-cell-opts (.defaults table) cell-defaults)
  (add-rows! table rows))
```

</details>
<details>
 <summary> <code>stage-add!</code>  </summary> 

```clojure
(defn stage-add! [ctx actor]
  (-> ctx stage-get (.addActor actor))
  ctx)
```

</details>
<details>
 <summary> <code>stage-get</code>  </summary> 

```clojure
(defn stage-get ^Stage [context]
  (:stage ((current-screen context) 1)))
```

</details>
<details>
 <summary> <code>tick-entities!</code> Calls tick system on all components of entities. </summary> 

```clojure
(defn tick-entities!
  "Calls tick system on all components of entities."
  [ctx entities]
  (reduce tick-system ctx entities))
```

</details>
<details>
 <summary> <code>update-mouseover-entity</code>  </summary> 

```clojure
(defn update-mouseover-entity [ctx]
  (let [entity (if (mouse-on-actor? ctx)
                 nil
                 (calculate-mouseover-entity ctx))]
    [(when-let [old-entity (ctx-mouseover-entity ctx)]
       [:e/dissoc old-entity :entity/mouseover?])
     (when entity
       [:e/assoc entity :entity/mouseover? true])
     (fn [ctx]
       (assoc ctx ctx-mouseover-entity entity))]))
```

</details>
<details>
 <summary> <code>widget->value</code>  </summary> 

```clojure
(defmulti widget->value (fn [[k _] _widget] (k->widget k)))
```

</details>
<details>
 <summary> <code>window-title-bar?</code> Returns true if the actor is a window title bar. </summary> 

```clojure
(defn window-title-bar?
  "Returns true if the actor is a window title bar."
  [actor]
  (when (instance? Label actor)
    (when-let [p (parent actor)]
      (when-let [p (parent p)]
        (and (instance? VisWindow p)
             (= (.getTitleLabel ^Window p) actor))))))
```

</details>

</details>

# player
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>player-clicked-inventory</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>player-clicked-skillmenu</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>player-entity</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>player-entity*</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>player-state-pause-game?</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>player-update-state</code>  </summary> 

```clojure

```

</details>

</details>

# props
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>def-attributes</code>  </summary> 

```clojure
(defn def-attributes
  {:metadoc/categories #{:cat/props}}
  [& attributes-data]
  {:pre [(even? (count attributes-data))]}
  (doseq [[k data] (partition 2 attributes-data)]
    (defcomponent* k {:data data})))
```

</details>
<details>
 <summary> <code>def-type</code>  </summary> 

```clojure
(defn def-type
 {:metadoc/categories #{:cat/props}}
 [k {:keys [schema overview]}]
  (defcomponent k
    {:data [:map (conj schema :property/id)]
     :overview overview}))
```

</details>

</details>

# systems
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>->mk</code> [[defsystem]] with params: `[_ ctx]` 

 Create component value. Default returns v. </summary> 

```clojure
(defsystem ->mk "Create component value. Default returns v." [_ ctx])
```

</details>
<details>
 <summary> <code>->value</code> [[defsystem]] with params: `[_]` 

 ... </summary> 

```clojure
(defsystem ->value "..." [_])
```

</details>
<details>
 <summary> <code>applicable?</code> [[defsystem]] with params: `[_ ctx]` 

 An effect will only be done (with do!) if this function returns truthy.
Required system for every effect, no default. </summary> 

```clojure
(defsystem applicable?
  "An effect will only be done (with do!) if this function returns truthy.
Required system for every effect, no default."
  [_ ctx])
```

</details>
<details>
 <summary> <code>clicked-inventory-cell</code> [[defsystem]] with params: `[_ cell]` 

 FIXME </summary> 

```clojure
(defsystem clicked-inventory-cell "FIXME" [_ cell])
```

</details>
<details>
 <summary> <code>clicked-skillmenu-skill</code> [[defsystem]] with params: `[_ skill]` 

 FIXME </summary> 

```clojure
(defsystem clicked-skillmenu-skill "FIXME" [_ skill])
```

</details>
<details>
 <summary> <code>create</code> [[defsystem]] with params: `[_ entity ctx]` 

 Create entity with eid for txs side-effects. Default nil. </summary> 

```clojure
(defsystem create "Create entity with eid for txs side-effects. Default nil."
  [_ entity ctx])
```

</details>
<details>
 <summary> <code>destroy</code> [[defsystem]] with params: `[_ entity ctx]` 

 FIXME </summary> 

```clojure
(defsystem destroy "FIXME" [_ entity ctx])
```

</details>
<details>
 <summary> <code>do!</code> [[defsystem]] with params: `[_ ctx]` 

  1. return new ctx if we change something in the ctx or have side effect -> will be recorded
  when returning a 'map?'

  2. return seq of txs -> those txs will be done recursively
  2.1 also seq of fns wih [ctx] param can be passed.

  3. return nil in case of doing nothing -> will just continue with existing ctx.

  do NOT do a effect/do inside a effect/do! because then we have to return a context
  and that means that transaction will be recorded and done double with all the sub-transactions
  in the replay mode
  we only want to record actual side effects, not transactions returning other lower level transactions </summary> 

```clojure
(defsystem do!
  " 1. return new ctx if we change something in the ctx or have side effect -> will be recorded
  when returning a 'map?'

  2. return seq of txs -> those txs will be done recursively
  2.1 also seq of fns wih [ctx] param can be passed.

  3. return nil in case of doing nothing -> will just continue with existing ctx.

  do NOT do a effect/do inside a effect/do! because then we have to return a context
  and that means that transaction will be recorded and done double with all the sub-transactions
  in the replay mode
  we only want to record actual side effects, not transactions returning other lower level transactions"
  [_ ctx])
```

</details>
<details>
 <summary> <code>enter</code> [[defsystem]] with params: `[_ ctx]` 

 FIXME </summary> 

```clojure
(defsystem enter "FIXME" [_ ctx])
```

</details>
<details>
 <summary> <code>exit</code> [[defsystem]] with params: `[_ ctx]` 

 FIXME </summary> 

```clojure
(defsystem exit  "FIXME" [_ ctx])
```

</details>
<details>
 <summary> <code>info-text</code> [[defsystem]] with params: `[_ ctx]` 

 Return info-string (for tooltips,etc.). Default nil. </summary> 

```clojure
(defsystem info-text "Return info-string (for tooltips,etc.). Default nil." [_ ctx])
```

</details>
<details>
 <summary> <code>manual-tick</code> [[defsystem]] with params: `[_ ctx]` 

 FIXME </summary> 

```clojure
(defsystem manual-tick "FIXME" [_ ctx])
```

</details>
<details>
 <summary> <code>op-apply</code> [[defsystem]] with params: `[_ base-value]` 

 FIXME </summary> 

```clojure
(defsystem op-apply "FIXME" [_ base-value])
```

</details>
<details>
 <summary> <code>op-order</code> [[defsystem]] with params: `[_]` 

 FIXME </summary> 

```clojure
(defsystem op-order "FIXME" [_])
```

</details>
<details>
 <summary> <code>op-value-text</code> [[defsystem]] with params: `[_]` 

 FIXME </summary> 

```clojure
(defsystem op-value-text "FIXME" [_])
```

</details>
<details>
 <summary> <code>pause-game?</code> [[defsystem]] with params: `[_]` 

 FIXME </summary> 

```clojure
(defsystem pause-game? "FIXME" [_])
```

</details>
<details>
 <summary> <code>player-enter</code> [[defsystem]] with params: `[_]` 

 FIXME </summary> 

```clojure
(defsystem player-enter "FIXME" [_])
```

</details>
<details>
 <summary> <code>render</code> [[defsystem]] with params: `[_ entity* g ctx]` 

 FIXME </summary> 

```clojure
(defsystem render "FIXME" [_ entity* g ctx])
```

</details>
<details>
 <summary> <code>render-above</code> [[defsystem]] with params: `[_ entity* g ctx]` 

 FIXME </summary> 

```clojure
(defsystem render-above "FIXME" [_ entity* g ctx])
```

</details>
<details>
 <summary> <code>render-below</code> [[defsystem]] with params: `[_ entity* g ctx]` 

 FIXME </summary> 

```clojure
(defsystem render-below "FIXME" [_ entity* g ctx])
```

</details>
<details>
 <summary> <code>render-info</code> [[defsystem]] with params: `[_ entity* g ctx]` 

 FIXME </summary> 

```clojure
(defsystem render-info "FIXME" [_ entity* g ctx])
```

</details>
<details>
 <summary> <code>screen-enter</code> [[defsystem]] with params: `[_ ctx]` 

 FIXME </summary> 

```clojure
(defsystem screen-enter "FIXME" [_ ctx])
```

</details>
<details>
 <summary> <code>screen-exit</code> [[defsystem]] with params: `[_ ctx]` 

 FIXME </summary> 

```clojure
(defsystem screen-exit  "FIXME" [_ ctx])
```

</details>
<details>
 <summary> <code>screen-render</code> [[defsystem]] with params: `[_ ctx]` 

 FIXME </summary> 

```clojure
(defsystem screen-render "FIXME" [_ ctx])
```

</details>
<details>
 <summary> <code>tick</code> [[defsystem]] with params: `[_ entity ctx]` 

 FIXME </summary> 

```clojure
(defsystem tick "FIXME" [_ entity ctx])
```

</details>
<details>
 <summary> <code>useful?</code> [[defsystem]] with params: `[_ ctx]` 

 Used for NPC AI.
Called only if applicable? is truthy.
For example use for healing effect is only useful if hitpoints is < max.
Default method returns true. </summary> 

```clojure
(defsystem useful?
  "Used for NPC AI.
Called only if applicable? is truthy.
For example use for healing effect is only useful if hitpoints is < max.
Default method returns true."
  [_ ctx])
```

</details>

</details>

# ui
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>->ArrRayCaster</code> Positional factory function for class clojure.ctx.ArrRayCaster. </summary> 

```clojure
(defrecord ArrRayCaster [arr width height]
  PFastRayCaster
  (fast-ray-blocked? [_ [start-x start-y] [target-x target-y]]
    (RayCaster/rayBlocked (double start-x)
                          (double start-y)
                          (double target-x)
                          (double target-y)
                          width ;(width boolean-2d-array)
                          height ;(height boolean-2d-array)
                          arr)))
```

</details>
<details>
 <summary> <code>->world</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>DrawItemOnCursor</code>  </summary> 

```clojure
(defprotocol DrawItemOnCursor
  (draw-item-on-cursor [g ctx]))
```

</details>
<details>
 <summary> <code>Grid</code>  </summary> 

```clojure
(defprotocol Grid
  (^{:metadoc/categories #{:cat/world}} cached-adjacent-cells [grid cell])
  (^{:metadoc/categories #{:cat/world}} rectangle->cells [grid rectangle])
  (^{:metadoc/categories #{:cat/world}} circle->cells    [grid circle])
  (^{:metadoc/categories #{:cat/world}} circle->entities [grid circle]))
```

</details>
<details>
 <summary> <code>GridCell</code>  </summary> 

```clojure
(defprotocol GridCell
  (^{:metadoc/categories #{:cat/world}} blocked? [cell* z-order])
  (^{:metadoc/categories #{:cat/world}} blocks-vision? [cell*])
  (^{:metadoc/categories #{:cat/world}} occupied-by-other? [cell* entity]
                      "returns true if there is some occupying body with center-tile = this cell
                      or a multiple-cell-size body which touches this cell.")
  (^{:metadoc/categories #{:cat/world}} nearest-entity          [cell* faction])
  (^{:metadoc/categories #{:cat/world}} nearest-entity-distance [cell* faction]))
```

</details>
<details>
 <summary> <code>GridPointEntities</code>  </summary> 

```clojure
(defprotocol GridPointEntities
  (^{:metadoc/categories #{:cat/ctx}} point->entities [ctx position]))
```

</details>
<details>
 <summary> <code>PFastRayCaster</code>  </summary> 

```clojure
(defprotocol PFastRayCaster
  (^{:metadoc/categories #{:cat/geom}} fast-ray-blocked? [_ start target]))
```

</details>
<details>
 <summary> <code>Pathfinding</code>  </summary> 

```clojure
(defprotocol Pathfinding
  (^{:metadoc/categories #{:cat/world}} potential-fields-follow-to-enemy [ctx eid]))
```

</details>
<details>
 <summary> <code>WASD-movement-vector</code>  </summary> 

```clojure
(defn WASD-movement-vector []
  (let [r (if (.isKeyPressed Gdx/input Input$Keys/D) [1  0])
        l (if (.isKeyPressed Gdx/input Input$Keys/A) [-1 0])
        u (if (.isKeyPressed Gdx/input Input$Keys/W) [0  1])
        d (if (.isKeyPressed Gdx/input Input$Keys/S) [0 -1])]
    (when (or r l u d)
      (let [v (add-vs (remove nil? [r l u d]))]
        (when (pos? (v-length v))
          v)))))
```

</details>
<details>
 <summary> <code>WorldGen</code>  </summary> 

```clojure
(defprotocol WorldGen
  (->world [ctx world-id]))
```

</details>
<details>
 <summary> <code>actor-id</code>  </summary> 

```clojure
(defn actor-id [^Actor actor]
  (.getUserObject actor))
```

</details>
<details>
 <summary> <code>actor-name</code>  </summary> 

```clojure
(defn actor-name [^Actor actor]
  (.getName actor))
```

</details>
<details>
 <summary> <code>add-actor!</code> Adds an actor as a child of this group, removing it from its previous parent. If the actor is already a child of this group, no changes are made. </summary> 

```clojure
(defn add-actor!
  "Adds an actor as a child of this group, removing it from its previous parent. If the actor is already a child of this group, no changes are made."
  [^Group group actor]
  (.addActor group actor))
```

</details>
<details>
 <summary> <code>add-listener!</code>  </summary> 

```clojure
(defn add-listener! [^Actor actor listener]
  (.addListener actor listener))
```

</details>
<details>
 <summary> <code>add-tooltip!</code> tooltip-text is a (fn [context] ) or a string. If it is a function will be-recalculated every show. </summary> 

```clojure
(defn add-tooltip!
  "tooltip-text is a (fn [context] ) or a string. If it is a function will be-recalculated every show."
  [^Actor actor tooltip-text]
  (let [text? (string? tooltip-text)
        label (VisLabel. (if text? tooltip-text ""))
        tooltip (proxy [Tooltip] []
                  ; hooking into getWidth because at
                  ; https://github.com/kotcrab/vis-blob/master/ui/src/main/java/com/kotcrab/vis/ui/widget/Tooltip.java#L271
                  ; when tooltip position gets calculated we setText (which calls pack) before that
                  ; so that the size is correct for the newly calculated text.
                  (getWidth []
                    (let [^Tooltip this this]
                      (when-not text?
                        (when-let [ctx @app-state]  ; initial tooltip creation when app context is getting built.
                          (.setText this (str (tooltip-text ctx)))))
                      (proxy-super getWidth))))]
    (.setAlignment label Align/center)
    (.setTarget  tooltip ^Actor actor)
    (.setContent tooltip ^Actor label)))
```

</details>
<details>
 <summary> <code>children</code> Returns an ordered list of child actors in this group. </summary> 

```clojure
(defn children
  "Returns an ordered list of child actors in this group."
  [^Group group]
  (seq (.getChildren group)))
```

</details>
<details>
 <summary> <code>clear-children!</code> Removes all actors from this group and unfocuses them. </summary> 

```clojure
(defn clear-children!
  "Removes all actors from this group and unfocuses them."
  [^Group group]
  (.clearChildren group))
```

</details>
<details>
 <summary> <code>clojure.ctx.proxy$com.kotcrab.vis.ui.widget.Tooltip$ff19274a</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>draw-item-on-cursor</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>find-ancestor-window</code>  </summary> 

```clojure
(defn find-ancestor-window ^Window [^Actor actor]
  (if-let [p (parent actor)]
    (if (instance? Window p)
      p
      (find-ancestor-window p))
    (throw (Error. (str "Actor has no parent window " actor)))))
```

</details>
<details>
 <summary> <code>map->ArrRayCaster</code> Factory function for class clojure.ctx.ArrRayCaster, taking a map of keywords to field values. </summary> 

```clojure
(defrecord ArrRayCaster [arr width height]
  PFastRayCaster
  (fast-ray-blocked? [_ [start-x start-y] [target-x target-y]]
    (RayCaster/rayBlocked (double start-x)
                          (double start-y)
                          (double target-x)
                          (double target-y)
                          width ;(width boolean-2d-array)
                          height ;(height boolean-2d-array)
                          arr)))
```

</details>
<details>
 <summary> <code>pack-ancestor-window!</code>  </summary> 

```clojure
(defn pack-ancestor-window! [^Actor actor]
  (.pack (find-ancestor-window actor)))
```

</details>
<details>
 <summary> <code>parent</code> Returns the parent actor, or null if not in a group. </summary> 

```clojure
(defn parent
  "Returns the parent actor, or null if not in a group."
  [^Actor actor]
  (.getParent actor))
```

</details>
<details>
 <summary> <code>remove!</code> Removes this actor from its parent, if it has a parent. </summary> 

```clojure
(defn remove!
  "Removes this actor from its parent, if it has a parent."
  [^Actor actor]
  (.remove actor))
```

</details>
<details>
 <summary> <code>remove-tooltip!</code>  </summary> 

```clojure
(defn remove-tooltip! [^Actor actor]
  (Tooltip/removeTooltip actor))
```

</details>
<details>
 <summary> <code>set-center!</code>  </summary> 

```clojure
(defn set-center! [^Actor actor x y]
  (set-position! actor
                 (- x (/ (.getWidth actor) 2))
                 (- y (/ (.getHeight actor) 2))))
```

</details>
<details>
 <summary> <code>set-id!</code>  </summary> 

```clojure
(defn set-id! [^Actor actor id]
  (.setUserObject actor id))
```

</details>
<details>
 <summary> <code>set-name!</code>  </summary> 

```clojure
(defn set-name! [^Actor actor name]
  (.setName actor name))
```

</details>
<details>
 <summary> <code>set-position!</code>  </summary> 

```clojure
(defn set-position! [^Actor actor x y]
  (.setPosition actor x y))
```

</details>
<details>
 <summary> <code>set-touchable!</code> :children-only, :disabled or :enabled. </summary> 

```clojure
(defn set-touchable!
  ":children-only, :disabled or :enabled."
  [^Actor actor touchable]
  (.setTouchable actor (case touchable
                         :children-only Touchable/childrenOnly
                         :disabled      Touchable/disabled
                         :enabled       Touchable/enabled)))
```

</details>
<details>
 <summary> <code>set-visible!</code>  </summary> 

```clojure
(defn set-visible! [^Actor actor bool]
  (.setVisible actor (boolean bool)))
```

</details>
<details>
 <summary> <code>toggle-visible!</code>  </summary> 

```clojure
(defn toggle-visible! [actor] ; used
  (set-visible! actor (not (visible? actor))))
```

</details>
<details>
 <summary> <code>visible?</code>  </summary> 

```clojure
(defn visible? [^Actor actor] ; used
  (.isVisible actor))
```

</details>

</details>

# utils
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>->tile</code>  </summary> 

```clojure
(defn ->tile [position]
  (mapv int position))
```

</details>
<details>
 <summary> <code>create-seed</code>  </summary> 

```clojure
(defn create-seed []
  (.nextLong (Random.)))
```

</details>
<details>
 <summary> <code>find-first</code> Returns the first item of coll for which (pred item) returns logical true.
  Consumes sequences up to the first match, will consume the entire sequence
  and return nil if no match is found. </summary> 

```clojure
(defn find-first
  "Returns the first item of coll for which (pred item) returns logical true.
  Consumes sequences up to the first match, will consume the entire sequence
  and return nil if no match is found."
  [pred coll]
  (first (filter pred coll)))
```

</details>
<details>
 <summary> <code>get-namespaces</code>  </summary> 

```clojure
(defn get-namespaces [packages]
  (filter #(packages (first (str/split (name (ns-name %)) #"\.")))
          (all-ns)))
```

</details>
<details>
 <summary> <code>get-rand-weighted-item</code> given a sequence of items and their weight, returns a weighted random item.
 for example {:a 5 :b 1} returns b only in about 1 of 6 cases </summary> 

```clojure
(defn get-rand-weighted-item
  "given a sequence of items and their weight, returns a weighted random item.
 for example {:a 5 :b 1} returns b only in about 1 of 6 cases"
  [weights]
  (let [result (rand-int (reduce + (map #(% 1) weights)))]
    (loop [r 0
           items weights]
      (let [[item weight] (first items)
            r (+ r weight)]
        (if (> r result)
          item
          (recur (int r) (rest items)))))))
```

</details>
<details>
 <summary> <code>get-rand-weighted-items</code>  </summary> 

```clojure
(defn get-rand-weighted-items [n group]
  (repeatedly n #(get-rand-weighted-item group)))
```

</details>
<details>
 <summary> <code>get-vars</code>  </summary> 

```clojure
(defn get-vars [nmspace condition]
  (for [[sym avar] (ns-interns nmspace)
        :when (condition avar)]
    avar))
```

</details>
<details>
 <summary> <code>high-weighted</code> for values of x 0-1 returns y values 0-1 with higher value of y than a linear function </summary> 

```clojure
(defn high-weighted "for values of x 0-1 returns y values 0-1 with higher value of y than a linear function"
  [x]
  (- 1 (Math/pow (- 1 x) 2)))
```

</details>
<details>
 <summary> <code>high-weighted-rand-nth</code>  </summary> 

```clojure
(defn high-weighted-rand-nth [coll]
  (nth coll (high-weighted-rand-int (count coll))))
```

</details>
<details>
 <summary> <code>if-chance</code>  </summary> 

```clojure
(defmacro if-chance
  ([n then]
    `(if-chance ~n ~then nil))
  ([n then else]
    `(if (percent-chance ~n) ~then ~else)))
```

</details>
<details>
 <summary> <code>percent-chance</code> perc is number between 0 and 100. </summary> 

```clojure
(defn percent-chance
  "perc is number between 0 and 100."
  ([perc random]
    (< (srand random)
       (/ perc 100)))
  ([perc]
    (percent-chance perc (Random.))))
```

</details>
<details>
 <summary> <code>rand-float-between</code>  </summary> 

```clojure
(defn rand-float-between [[lower upper]]
  (+ lower (rand (- upper lower))))
```

</details>
<details>
 <summary> <code>rand-int-between</code> returns a random integer between lower and upper bounds inclusive. </summary> 

```clojure
(defn rand-int-between
  "returns a random integer between lower and upper bounds inclusive."
  ([[lower upper]]
    (rand-int-between lower upper))
  ([lower upper]
    (+ lower (rand-int (inc (- upper lower))))))
```

</details>
<details>
 <summary> <code>readable-number</code>  </summary> 

```clojure
(defn readable-number [^double x]
  {:pre [(number? x)]} ; do not assert (>= x 0) beacuse when using floats x may become -0.000...000something
  (if (or
        (> x 5)
        (approx-numbers x (int x) 0.001)) ; for "2.0" show "2" -> simpler
    (int x)
    (round-n-decimals x 2)))
```

</details>
<details>
 <summary> <code>safe-get</code>  </summary> 

```clojure
(defn safe-get [m k]
  (let [result (get m k ::not-found)]
    (if (= result ::not-found)
      (throw (IllegalArgumentException. (str "Cannot find " (pr-str k))))
      result)))
```

</details>
<details>
 <summary> <code>safe-merge</code>  </summary> 

```clojure
(defn safe-merge [m1 m2]
  {:pre [(not-any? #(contains? m1 %) (keys m2))]}
  (merge m1 m2))
```

</details>
<details>
 <summary> <code>srand</code>  </summary> 

```clojure
(defn srand
  ([random] (.nextFloat ^Random random))
  ([n random] (* n (srand random))))
```

</details>
<details>
 <summary> <code>srand-int</code>  </summary> 

```clojure
(defn srand-int [n random]
  (int (srand n random)))
```

</details>
<details>
 <summary> <code>sshuffle</code> Return a random permutation of coll </summary> 

```clojure
(defn sshuffle
  "Return a random permutation of coll"
  ([coll random]
    (when coll
      (let [al (java.util.ArrayList. ^java.util.Collection coll)]
        (java.util.Collections/shuffle al random)
        (clojure.lang.RT/vector (.toArray al)))))
  ([coll]
    (sshuffle coll (Random.))))
```

</details>
<details>
 <summary> <code>tile->middle</code>  </summary> 

```clojure
(defn tile->middle [position]
  (mapv (partial + 0.5) position))
```

</details>
<details>
 <summary> <code>val-max-ratio</code> If mx and v is 0, returns 0, otherwise (/ v mx) </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/utils}} val-max-ratio
  "If mx and v is 0, returns 0, otherwise (/ v mx)"
  [[^int v ^int mx]]
  {:pre [(m/validate val-max-schema [v mx])]}
  (if (and (zero? v) (zero? mx))
    0
    (/ v mx)))
```

</details>
<details>
 <summary> <code>when-chance</code>  </summary> 

```clojure
(defmacro when-chance [n & more]
  `(when (percent-chance ~n)
     ~@more))
```

</details>

</details>

# world
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>blocked?</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>blocks-vision?</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>cached-adjacent-cells</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>cells->entities</code>  </summary> 

```clojure
(defn ^{:metadoc/categories #{:cat/world}} cells->entities [cells*]
  (into #{} (mapcat :entities) cells*))
```

</details>
<details>
 <summary> <code>circle->cells</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>circle->entities</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>nearest-entity</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>nearest-entity-distance</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>occupied-by-other?</code> returns true if there is some occupying body with center-tile = this cell
                      or a multiple-cell-size body which touches this cell. </summary> 

```clojure

```

</details>
<details>
 <summary> <code>potential-fields-follow-to-enemy</code>  </summary> 

```clojure

```

</details>
<details>
 <summary> <code>rectangle->cells</code>  </summary> 

```clojure

```

</details>

</details>

