# JS-events-2

## Try the identifier helper in isolation

Load [index.html](index.html), open the browser console, and call `generateUniqueId()` a few times. The helper in [script.js](script.js) prefixes a random base-36 substring with `event_`. Its name does not make it a uniqueness guarantee: there is no collision check or persistent counter in the helper.
