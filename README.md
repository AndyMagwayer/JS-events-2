# JS-events-2

Source: [index.html](index.html).

## Keep ID generation separate from the event timestamp

[script.js](script.js) returns a random `event_`-prefixed token and does not include time information. Sorting these IDs alphabetically cannot reconstruct event order. For an event log, keep an explicit insertion sequence or timestamp as a separate field, then test ordering independently from the random identifier.
