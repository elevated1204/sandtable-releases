# Sand table — app releases

This repository holds the release downloads for a kinetic sand table's
Raspberry Pi app. The table checks here about once an hour and installs any new
version on its own, in the gap between patterns — rolling back by itself if a
version won't start.

![The web app: a live preview of the drawing, playback controls, and the playlist](docs/screenshots/dashboard.png)

Each release attaches the Pi web app and its patterns as `sandtable.tar.gz`.
There's nothing to run here by hand; this is just where the table gets its updates.

![The pattern library, with a thumbnail of each pattern](docs/screenshots/pattern-library.png)

The physical table is based on the
[DIY Machines kinetic sand coffee table](https://www.diymachines.co.uk/kinetic-sand-art-coffee-table-self-drawing).