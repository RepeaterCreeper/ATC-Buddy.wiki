## Coordinate Based Events
**This feature is being tested and may have some issues. Use at your own risk.**

Coordinate Based Events is a feature that allows for custom events to occur when a plane enters a rectangular bounding box. This bounding box is setup by the user by marking the bottom left corner and the top right corner of the bounding box. ATC Buddy will then do the rest of the calculation to form a box around specified region, give or take a few pixels or so.

### Variables
These variables can be used in a `event` block.

* `callsign`
    * Get the callsign of the aircraft that just entered the bounding box.
* `dep_runway`
    * This will return the departure runway, to set this up you need to put in the remarks: `{"dep_runway": "xx"}``
* `scratchpad`
    * Returns the scratchpad code given there is one entered. If not, it will return `??`