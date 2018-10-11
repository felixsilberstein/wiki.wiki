Attaches any DOM element to the current component's scope, allowing scoped CSS to be applied to external portions of HTML.

Usage:

```html
<template>
  <v-dialog v-add-to-style-scope="'.overlay'"  ...
```

This adds any element with class="overlay" the scope if of the current component, like in this case the v-dialog overlay.

