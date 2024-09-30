
# context
* ` :context/assets `  
```clojure
 On create recursively searches resources folder for all sounds and images with wav, and png, bmp.
        and loads those assets.

        Example data:
        {:folder "resources/",
         :image-file-extensions #{"png" "bmp"},
         :sound-file-extensions #{"wav"}} 
;;
 {:data :some, :params {"->mk" [_ _ctx]}}
 
```
* ` :context/config `  
```clojure
 nil 
;;
 {:data [:map [:tag :configs]], :params {"->mk" [_ _ctx]}}
 
```
* ` :context/graphics `  
```clojure
 nil 
;;
 {:data [:map [:cursors :default-font :views]],
 :params
 {"->mk" [_ _ctx],
  "destroy!"
  [[_ {:keys [batch shape-drawer-texture default-font cursors]}]]}}
 
```
* ` :context/screens `  
```clojure
 nil 
;;
 {:data :some, :params {"->mk" [_ ctx], "destroy!" [_]}}
 
```
* ` :context/tiled-map-renderer `  
```clojure
 nil 
;;
 {:data :some, :params {"->mk" [_ _ctx]}}
 
```
* ` :context/vis-ui `  
```clojure
 nil 
;;
 {:data [:enum [:skin-scale/x1 :skin-scale/x2]],
 :params {"->mk" [_ _ctx], "destroy!" [_]}}
 
```
