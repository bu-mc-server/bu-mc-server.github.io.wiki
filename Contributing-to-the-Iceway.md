This page explains how to contribtute to the Icecway. You can add stations, lines, and turns to the Iceway map. For each of these, you should fork the repo, make your desired changes, and submit a pr. Feel free to ping me to approve your pr on discord: @theholychickn.

# Adding a station without extending a line

Simply go to [the config json](/bu-mc-server/bu-mc-server.github.io/tree/main/src/main/resources/config.json), find the line you want to put a station on, and add an entry to the json file, following the template:
```json
{
    "name": "the name of the station, as a string",
    "x": the x coordinates of the station as an int,
    "z": the z coordinates of the station as an int
}
```
For example,
```json
{
    "name": "Cartografton",
    "x": -14506,
    "z": -1294
}
```
See my [standards for measuring station coordinates](contributing-to-the-iceway/standards-for-measuring-station-coordinates). Note that the lines are divided into `East` and `West` divisions (`East is old spawn, `West` is new spawn), and a line can have stations in both division at once (eg. the blue line). Make sure you are working in the correct division.

# Standards for measuring station coordinates

test