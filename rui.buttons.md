Namespace `rui.buttons` contains components for Bootstrap's buttons.

A simple usage:

```clojure
(require '[rui.buttons :as buttons])

[buttons/button-primary "Submit" submit-button-handler]])
```

`buttons` namespace contains following shortcuts for button types:
* primary
* secondary
* danger
* success
* warning
* info
* light
* dark

Buttons support states like `enabled?`, `waiting?`:

```clojure
[buttons/button-primary "Submit" submit-button-handler :enabled? false] ;; doesn't fire the handler when clicked
[buttons/button-primary "Submit" submit-button-handler :waiting? true] ;; show a spinner inside
```

[Full example with more options](https://github.com/druids/rui/blob/master/dev/src/cljs/rui_demo/buttons.cljs) and [source code](https://github.com/druids/rui/blob/master/src/cljs/rui/buttons/components.cljs)
