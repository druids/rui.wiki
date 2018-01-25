Namespace `rui.flash` contains components for flash messages. A flash message is rendered as Bootstrap's alert. A list of messages is displays like this:

```clojure
(require '[rui.flash.components :refer [flash]]
         '[rui.flash.core :refer [add-message db->messages]])

[flash (db->messages db)]])
```

Where `db` is Re-frame's state. New message can be added via helper function `add-message`:

```clojure
(add-message db :info "Hallo")
```

A message disappears after timeout or closing the message could be disabled.

```clojure
(add-message db severity text timeout id dismissible?)
```

[Full example](https://github.com/druids/rui/blob/master/dev/src/cljs/rui_demo/flash.cljs) and [source code](https://github.com/druids/rui/blob/master/src/cljs/rui/flash/components.cljs)
