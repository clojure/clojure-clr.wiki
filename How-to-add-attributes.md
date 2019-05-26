If you were to add attributes, such as `[Test]` to say a function, you'd do it like:

```clojure
(defn ^{Attribute "Test"} foo
  [arg]
  ...)
```

Also see [this exchange from the mail list](https://groups.google.com/forum/#!topic/clojure-clr/MgomkqFzP0k).