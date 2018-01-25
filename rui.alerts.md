Namespace `rui.alerts` contains components for Bootstrap's alerts.

```clojure
(require '[rui.alerts.components :refer [alert alert-danger]])

[alert "danger"] "An error occurred"])
```
to render `danger` alert. Or you can use created shortcuts:

```clojure
(alert-danger "An error occurred")
```
All alerts takes `rest` arguments as children, thus you can do:

```clojure
(alert-danger [:p "An error occurred"] [:p "Second line"])
```

[Source code](https://github.com/druids/rui/blob/master/src/cljs/rui/alerts/components.cljs)
