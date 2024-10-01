# TODO 

* component jump to source, show code, same like vars?
* also `:private` ?
* no schema / for ex. context only `->mk`, `destroy!`, and `:data`, `:doc` ? => check/assert/all components.., have to be in proper namespace...

# context
## ` :context/assets ` 
* ` :doc `

```clojure
On create recursively searches resources folder for all sounds and images with wav, and png, bmp.
and loads those assets.

Example data:
{:folder "resources/",
 :image-file-extensions #{"png" "bmp"},
 :sound-file-extensions #{"wav"}}
```

* ` :data `

```clojure
:some
```

* ` :params `

```clojure
{"->mk" [_ _ctx]}
```

## ` :context/config ` 
* ` :data `

```clojure
[:map [:tag :configs]]
```

* ` :params `

```clojure
{"->mk" [_ _ctx]}
```

## ` :context/graphics ` 
* ` :data `

```clojure
[:map [:cursors :default-font :views]]
```

* ` :params `

```clojure
{"->mk" [_ _ctx], "destroy!" [[_ {:keys [batch shape-drawer-texture default-font cursors]}]]}
```

## ` :context/screens ` 
* ` :data `

```clojure
:some
```

* ` :params `

```clojure
{"->mk" [_ ctx], "destroy!" [_]}
```

## ` :context/tiled-map-renderer ` 
* ` :data `

```clojure
:some
```

* ` :params `

```clojure
{"->mk" [_ _ctx]}
```

## ` :context/vis-ui ` 
* ` :data `

```clojure
[:enum [:skin-scale/x1 :skin-scale/x2]]
```

* ` :params `

```clojure
{"->mk" [_ _ctx], "destroy!" [_]}
```

