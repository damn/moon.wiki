* Check collisions:

```clojure
(comment
 (require 'clojure.set)
 (clojure.set/intersection (set (keys (ns-interns 'clojure.gdx)))
                           (set (keys (ns-interns *ns*)))))
```

* Update `doc/categories.edn`

* Update `.vimrc` clojure syntax via `(->gdx-public-names-vimrc "output.file")` and restart editor

* generate docs: `sh doc/push`


# Ideas

* viewport-width/height, tiledmap, grid2d, etc. Width/Height, add!