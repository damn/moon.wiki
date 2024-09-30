
# context
* ` :context/assets `  
```clojure
 {:data :some, :params {"->mk" [_ _ctx]}}
 
```
* ` :context/config `  
```clojure
 {:data [:map [:tag :configs]], :params {"->mk" [_ _ctx]}}
 
```
* ` :context/graphics `  
```clojure
 {:data [:map [:cursors :default-font :views]],
 :params
 {"->mk" [_ _ctx],
  "destroy!"
  [[_ {:keys [batch shape-drawer-texture default-font cursors]}]]}}
 
```
* ` :context/screens `  
```clojure
 {:data :some, :params {"->mk" [_ ctx], "destroy!" [_]}}
 
```
* ` :context/tiled-map-renderer `  
```clojure
 {:data :some, :params {"->mk" [_ _ctx]}}
 
```
* ` :context/vis-ui `  
```clojure
 {:data [:enum [:skin-scale/x1 :skin-scale/x2]],
 :params {"->mk" [_ _ctx], "destroy!" [_]}}
 
```
