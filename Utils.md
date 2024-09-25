# 🔧 Utils
<details>
 <summary> Vars </summary> 

<details>
 <summary> <code>->tile</code> </summary> 

```clojure
(defn ^:🔧 ->tile [position]
  (mapv int position))
```

</details>
<details>
 <summary> <code>find-first</code> </summary> 

```clojure
(defn ^:🔧 find-first ; from clojure.contrib.seq-utils (discontinued in 1.3)
  "Returns the first item of coll for which (pred item) returns logical true.
  Consumes sequences up to the first match, will consume the entire sequence
  and return nil if no match is found."
  [pred coll]
  (first (filter pred coll)))
```

</details>
<details>
 <summary> <code>index-of</code> </summary> 

```clojure
(defn ^:🔧 index-of [k ^clojure.lang.PersistentVector v]
  (let [idx (.indexOf v k)]
    (if (= -1 idx)
      nil
      idx)))
```

</details>
<details>
 <summary> <code>k->pretty-name</code> </summary> 

```clojure
(defn ^:🔧 k->pretty-name [k]
  (str/capitalize (name k)))
```

</details>
<details>
 <summary> <code>mapvals</code> </summary> 

```clojure
(defn ^:🔧 mapvals [f m]
  (into {} (for [[k v] m]
             [k (f v)])))
```

</details>
<details>
 <summary> <code>readable-number</code> </summary> 

```clojure
(defn ^:🔧 readable-number [^double x]
  {:pre [(number? x)]} ; do not assert (>= x 0) beacuse when using floats x may become -0.000...000something
  (if (or
        (> x 5)
        (approx-numbers x (int x) 0.001)) ; for "2.0" show "2" -> simpler
    (int x)
    (round-n-decimals x 2)))
```

</details>
<details>
 <summary> <code>remove-one</code> </summary> 

```clojure
(defn ^:🔧 remove-one [coll item]
  (let [[n m] (split-with (partial not= item) coll)]
    (concat n (rest m))))
```

</details>
<details>
 <summary> <code>safe-get</code> </summary> 

```clojure
  (defn ^:🔧 safe-get [m k]
    (let [result (get m k obj)]
      (if (= result obj)
        (throw (IllegalArgumentException. (str "Cannot find " (pr-str k))))
        result)))
```

</details>
<details>
 <summary> <code>safe-merge</code> </summary> 

```clojure
(defn ^:🔧 safe-merge [m1 m2]
  {:pre [(not-any? #(contains? m1 %) (keys m2))]}
  (merge m1 m2))
```

</details>
<details>
 <summary> <code>tile->middle</code> </summary> 

```clojure
(defn ^:🔧 tile->middle [position]
  (mapv (partial + 0.5) position))
```

</details>

</details>
