Like the [configuration](https://github.com/grote/osm2gtfs/wiki/Configuration), every city or area need to have a way to define the times of the public transport. While in the past every city needed to come up with its own solution coded in Python, we are currently working in [#73](https://github.com/grote/osm2gtfs/pull/73) to standardize a way making it possible to use _osm2gtfs_ without having to code anything.

## Timetable

To complete the OpenStreetMap data with time information, cities or areas can create a `timetable.json` which contains all information about trips of their public transport. It is possible to just put the `timetable.json` in the `data` directory of _osm2gtfs_, but for various reasons it is better to publish the file somewhere publicly and define its link in the configuration:
```json
"timetable": "https://..." # Link to raw version of timetable.json
```

One way to publish the timetable is creating a GitHub repository like the one for [Estelí, Nicaragua](https://github.com/mapanica/pt-data-esteli).

### General information

Before starting with the actual timetable information, the file needs to define some general information about itself.

#### start_date

The date (ISO 8601) when the information start to be valid.

```json
"start_date": "2017-10-18"
```

#### end_date

The date (ISO 8601) when the information end to be valid.

```json
"end_date": "2017-11-18"
```

#### network

The name of the network. Should be equal to the information in OpenStreetMap and the configuration.

```json
"network": "NI-Estelí"
```

#### operator

The name of the company or institution operating the public transport. Should be equal to the information in OpenStreetMap and the configuration.

```json
"operator": "Alcaldía Estelí"
```

#### source

The source of the information provided in this file. Should be a link but can also be a comment.

```json
"source": "knowledge"
```

#### updated

The date (ISO 8601) when the information in this file were updated the last time.

```json
"updated": "2017-10-18"
```

#### excluded_lines

An array of strings with `ref`s of lines to be excluded from the GTFS generation.

```json
"excluded_lines": [
    "1",
    "2",
    "4",
    "5"
]
```

### lines

An array of objects with information about trips of lines. A trip contains information about the starting and the ending station, the service period and its exceptions, the array of stations and the times of the public transport instance at the line's stops.

```json
"lines": {
    "3": [
        {
            "from": "Hospital",
            "to": "Sandino",
            "exceptions": [
                "2017-12-25"
            ],
            "service": [
                "Mo-So"
            ],
            "stations": [
                "Hospital",
                "Mercado",
                "Sandino"
            ],
            "times": [
                [
                    "07:00",
                    "07:14",
                    "08:00"
                ],
                [
                    "07:20",
                    "07:34",
                    "08:20"
                ]
            ]
        },
        {
            ...
        }
    ],
    "6": [
        {
            ...
        }
    ]
}