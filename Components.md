
# context
* :context/assets  
```
 {:data :some, :params {"->mk" [_ _ctx]}}
 
```
* :context/config  
```
 {:data [:map [:tag :configs]], :params {"->mk" [_ _ctx]}}
 
```
* :context/graphics  
```
 {:data [:map [:cursors :default-font :views]],
 :params
 {"->mk" [_ _ctx],
  "destroy!"
  [[_ {:keys [batch shape-drawer-texture default-font cursors]}]]}}
 
```
* :context/screens  
```
 {:data :some, :params {"->mk" [_ ctx], "destroy!" [_]}}
 
```
* :context/tiled-map-renderer  
```
 {:data :some, :params {"->mk" [_ _ctx]}}
 
```
* :context/vis-ui  
```
 {:data [:enum [:skin-scale/x1 :skin-scale/x2]],
 :params {"->mk" [_ _ctx], "destroy!" [_]}}
 
```
