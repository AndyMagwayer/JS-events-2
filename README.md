# JS-events-2

Source: [index.html](index.html).

## Do not rely on the legacy substring helper

[script.js](script.js) uses `Math.random().toString(36).substr(2, 9)`. For a modern JavaScript exercise, `slice(2, 11)` expresses the equivalent start/end positions without the legacy `substr` method. Test the string transformation with a fixed input such as `0.abcdefghijk` (which should yield `abcdefghi`), separately from testing random ID generation.
