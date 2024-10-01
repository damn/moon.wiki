* Check collisions:

```clojure
(comment
 (require 'clojure.set)
 (clojure.set/intersection (set (keys (ns-interns 'clojure.gdx)))
                           (set (keys (ns-interns *ns*)))))
```

* Update `doc/categories.edn`

* Update `.vimrc`, restart vim.

* generate docs

* ? 