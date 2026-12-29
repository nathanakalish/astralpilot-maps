# Maps for Astralpilot

Roads of the USA and Canada with their speed limits and names, in small files. [Astralpilot](https://github.com/nathanakalish/astralpilot) downloads the ones around the car when
its speed limit sign or street name is switched on.

They are made from [OpenStreetMap](https://www.openstreetmap.org/copyright) once a month, by the [workflow](.github/workflows/maps.yaml) in this repository. A wrong or
missing speed limit is best put right [on OpenStreetMap itself](https://www.openstreetmap.org/fixthemap): everybody gets it, and so does the next set of maps.

## What is in them

- One file for every square of 2 by 2 degrees, named after its southwest corner: `N40W102.npz`.
- For every public road its shape (off by 1.5 m at most), the speed limit in each direction, in mph or km/h as on its signs, its kind, whether it is one-way, and its name or number. No addresses, no
  buildings, no driveways or parking lots.
- [`index.json`](index.json) has the release the current files are in, their sizes and checksums, and which files each state needs. Canada has a part of its own in it, `canada`, with its
  provinces and territories and the files that no state needs. A file at the border has the roads of both countries.

The files are zipped numpy arrays. [square.py](https://github.com/nathanakalish/astralpilot/blob/dev/openpilot/astralpilot/maps/square.py) reads them, and
[build.py](https://github.com/nathanakalish/astralpilot/blob/dev/openpilot/astralpilot/maps/build.py) makes them.

## License

© OpenStreetMap contributors. The maps are a database derived from OpenStreetMap and are, as that is, under the
[Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL) 1.0, see [LICENSE](LICENSE). The extracts they are made from come from
[Geofabrik](https://download.geofabrik.de/).
