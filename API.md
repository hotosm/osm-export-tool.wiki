[Create Export](#create-an-export)

[List Exports](#list-exports)

##Export API Endpoint

`/api/jobs`

Main endpoint for export creation and managment. Provides endpoints
for creating, listing and deleting export jobs.
    
Updates to existing exports are not supported as exports can be cloned.

###Create an export

**POST** `/api/jobs`

Request data can be posted as either `application/x-www-form-urlencoded` or `application/json`.

**Request parameters**:
    
* **name** (required): The name of the export.
* **description** (required): A description of the export.
* **event**: The project or event associated with this export, eg Nepal Activation.
* **xmin** (required): The minimum longitude coordinate.
* **ymin** (required): The minimum latitude coordinate.
* **xmax** (required): The maximum longitude coordinate.
* **ymax** (required): The maximum latitude coordinate.
* **formats** (required): One of the supported export formats ([html](http://export.hotosm.org/api/formats) or [json](http://export.hotosm.org/api/formats.json)).
    * Use the format `slug` as the value of the formats parameter, eg `formats=thematic&formats=shp`.
* **preset**: One of the published preset files ([html](http://export.hotosm.org/api/configurations) or [json](http://export.hotosm.org/api/configurations.json)).
    * Use the `uid` as the value of the preset parameter, eg `preset=eed84023-6874-4321-9b48-2f7840e76257`.
    * If no preset parameter is provided, then the default [HDM](http://export.hotosm.org/api/hdm-data-model?format=json) tags will be used for the export.
* **published**: `true` if this export is to be published globally, `false` otherwise.
    * Unpublished exports will be purged from the system 48 hours after they are created.
        
####Example JSON Request
    
This example will create a publicly published export using the default set of HDM tags
for an area around Dar es Salaam, Tanzania. The export will create thematic shapefile, shapefile and kml files.

```json 
    {
        "name": "Dar es Salaam",
        "description": "A description of the test export",
        "event": "A HOT project or activation",
        "xmin": 39.054879,
        "ymin": -7.036697,
        "xmax": 39.484149,
        "ymax": -6.610281,
        "formats": ["thematic", "shp", "kml"],
        "published": "true"
    }
```  
To create an export with a default set of tags, save the example json request
to a local file called **request.json** and run the following command from the
directory where the file is saved. You will need an access token. We can provide this on request.
    
<code>
curl -v -H "Content-Type: application/json" -H "Authorization: Token [your token]"
--data @request.json http://export.hotosm.org/api/jobs
</code>
    
To monitor the resulting export run retreive the `uid` value from the returned json
and call the Run api `/api/runs?job_uid=the_returned_uid`

###List exports

**GET** `/api/jobs`

Returns an JSON array of exports.

**Request parameters**

* **page_size**: The number of results to return per page (default 10).
* **page**: The page of results to return.

The response will contain `Link` and `Content-Range` headers which can be used for pagination, for example:

```
Link:<http://export.hotosm.org/api/jobs.json?page=6&page_size=2>; rel="next", <http://export.hotosm.org/api/jobs.json?page=4&page_size=2>; rel="prev"
Content-Range: results 9-10/42
```
The returned JSON has the following format:

```json
[
    {
        "uid": "23a794ce-316e-48f1-891a-da44436dfb00",
        "url": "http://export.hotosm.org/api/jobs/23a794ce-316e-48f1-891a-da44436dfb00",
        "name": "Dar es Salaam",
        "description": "A description of the test export",
        "event": "",
        "created_at": "2015-10-14T13:38:26.473511Z",
        "owner": "the_owner",
        "extent": {
            "type": "Feature",
            "properties": {
                "uid": "23a794ce-316e-48f1-891a-da44436dfb00",
                "name": "Dar es Salaam"
            },
            "geometry": {
                "type": "Polygon",
                "coordinates": [
                    [
                        [
                            39.054879,
                            -7.036697
                        ],
                        [
                            39.054879,
                            -6.610281
                        ],
                        [
                            39.484149,
                            -6.610281
                        ],
                        [
                            39.484149,
                            -7.036697
                        ],
                        [
                            39.054879,
                            -7.036697
                        ]
                    ]
                ]
            }
        },
        "region": {
            "uid": "c5d55b6e-73c0-4c0d-87af-c4c74afb6a15",
            "name": "Africa",
            "description": "African region",
            "url": "http://export.hotosm.org/api/regions/c5d55b6e-73c0-4c0d-87af-c4c74afb6a15"
        },
        "published": false
    },
    ...
]
```

###Retrieve Export

**Get** `/api/export_uid`

Return the export with the specified `uid`.

```json
{
    "uid": "aedc2fdf-35a9-4c08-956c-6089d6b2f6dd",
    "url": "http://hot.geoweb.io/api/jobs/aedc2fdf-35a9-4c08-956c-6089d6b2f6dd",
    "name": "Dar es Salaam",
    "description": "A description of the test export",
    "event": "A HOT project or activation",
    "created_at": "2015-10-14T12:49:18.264186Z",
    "owner": "bjohare",
    "exports": [
        {
            "uid": "317acc7d-daa8-4699-beba-b274cb59c99d",
            "url": "http://hot.geoweb.io/api/formats/obf",
            "slug": "obf",
            "name": "OBF Format",
            "description": "OSMAnd OBF"
        },
        {
            "uid": "c81bab45-e0fc-4cc4-ba1e-58964b4e9fcf",
            "url": "http://hot.geoweb.io/api/formats/shp",
            "slug": "shp",
            "name": "ESRI Shapefile Format",
            "description": "Esri SHP (OSM Schema)"
        },
        {
            "uid": "db68fa20-8336-4a8c-8557-a6ac7abec52e",
            "url": "http://hot.geoweb.io/api/formats/kml",
            "slug": "kml",
            "name": "KML Format",
            "description": "Google Earth KMZ"
        },
        {
            "uid": "969041af-b32a-4c6b-be2f-27af5af11cce",
            "url": "http://hot.geoweb.io/api/formats/garmin",
            "slug": "garmin",
            "name": "Garmin Map Format",
            "description": "Garmin Map"
        },
        {
            "uid": "77e36177-58b2-410d-8886-4e53934950f0",
            "url": "http://hot.geoweb.io/api/formats/thematic",
            "slug": "thematic",
            "name": "ESRI Shapefile Format (Thematic)",
            "description": "Esri SHP (Thematic Schema)"
        }
    ],
    "configurations": [],
    "published": false,
    "feature_save": false,
    "feature_pub": false,
    "region": {
        "uid": "c5d55b6e-73c0-4c0d-87af-c4c74afb6a15",
        "name": "Africa",
        "description": "African region",
        "url": "http://hot.geoweb.io/api/regions/c5d55b6e-73c0-4c0d-87af-c4c74afb6a15"
    },
    "extent": {
        "type": "Feature",
        "properties": {
            "uid": "aedc2fdf-35a9-4c08-956c-6089d6b2f6dd",
            "name": "Dar es Salaam"
        },
        "geometry": {
            "type": "Polygon",
            "coordinates": [
                [
                    [
                        39.054879,
                        -7.036697
                    ],
                    [
                        39.054879,
                        -6.610281
                    ],
                    [
                        39.484149,
                        -6.610281
                    ],
                    [
                        39.484149,
                        -7.036697
                    ],
                    [
                        39.054879,
                        -7.036697
                    ]
                ]
            ]
        }
    },
    "tags": [
        {
            "key": "building",
            "value": "yes",
            "data_model": "HDM",
            "geom_types": [
                "polygon"
            ]
        },
        {
            "key": "building",
            "value": "residential",
            "data_model": "HDM",
            "geom_types": [
                "polygon"
            ]
        },
        {
            "key": "building",
            "value": "school",
            "data_model": "HDM",
            "geom_types": [
                "polygon"
            ]
        },
        {
            "key": "building",
            "value": "stadium",
            "data_model": "HDM",
            "geom_types": [
                "polygon"
            ]
        },
        {
            "key": "building",
            "value": "industrial",
            "data_model": "HDM",
            "geom_types": [
                "polygon"
            ]
        },
        {
            "key": "building",
            "value": "church",
            "data_model": "HDM",
            "geom_types": [
                "polygon"
            ]
        },
        {
            "key": "building",
            "value": "mosque",
            "data_model": "HDM",
            "geom_types": [
                "polygon"
            ]
        },
        {
            "key": "building",
            "value": "synagogue",
            "data_model": "HDM",
            "geom_types": [
                "polygon"
            ]
        },
        {
            "key": "addr:housenumber",
            "value": "",
            "data_model": "HDM",
            "geom_types": [
                "polygon",
                "point"
            ]
        },
        ...
    ]
}
```
