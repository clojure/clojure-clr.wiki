If you were to add attributes, such as `[Test]` to say a function, you'd do it like:

```clojure
(defun ^{Attribute "Test"} foo
  [arg]
  ...)
```