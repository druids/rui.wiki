Namespace `rui.icons` contains components for Font Awesome icons and icons wrappers.

Simple FA icon:
```clojure
(require '[rui.icons :as icons]])

[icons/fa "gear"]])
```

For a spinning icon use second argument:

```clojure
[icons/fa "gear" true]
```

Of course you can pass BEM modifiers and override element's attributes like this:

```clojure
[icons/fa "gear" true :attrs {:id "fa-gear"} :modifiers ["spinning"]]
```

When you need to align an icon and text use:

```clojure
[icons/icon-label [fa "download"] "Download"]
```

For opposite order use:

```clojure
[icons/label-icon "Download" [fa "download"]]
```

[Full example](https://github.com/druids/rui/blob/master/dev/src/cljs/rui_demo/icons.cljs) and [source code](https://github.com/druids/rui/blob/master/src/cljs/rui/icons/components.cljs)
