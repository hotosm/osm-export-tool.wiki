* [Create Export](#create-an-export)
* [List Exports](#list-exports)
* [Retrieve Export] (#retrieve-export)
* [Retrieve Run] (#run-api)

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
    
To monitor the resulting export `Run` retrieve the `uid` value from the returned json
and use the [Run API](#run-api). See [Retrieve Export API](#retrieve-export) for example of return format.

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

Return the export with the specified `uid`. Returns a more detailed representation than the list api.

<code>
curl -v -H "Content-Type: application/json" -H "Authorization: Token [your token]" http://export.hotosm.org/api/jobs/aedc2fdf-35a9-4c08-956c-6089d6b2f6dd
</code>

```json
{
    "uid": "aedc2fdf-35a9-4c08-956c-6089d6b2f6dd",
    "url": "http://export.hotosm.org/api/jobs/aedc2fdf-35a9-4c08-956c-6089d6b2f6dd",
    "name": "Dar es Salaam",
    "description": "A description of the test export",
    "event": "A HOT project or activation",
    "created_at": "2015-10-14T12:49:18.264186Z",
    "owner": "the_owner",
    "exports": [
        {
            "uid": "317acc7d-daa8-4699-beba-b274cb59c99d",
            "url": "http://export.hotosm.org/api/formats/obf",
            "slug": "obf",
            "name": "OBF Format",
            "description": "OSMAnd OBF"
        },
        {
            "uid": "c81bab45-e0fc-4cc4-ba1e-58964b4e9fcf",
            "url": "http://export.hotosm.org/api/formats/shp",
            "slug": "shp",
            "name": "ESRI Shapefile Format",
            "description": "Esri SHP (OSM Schema)"
        },
        {
            "uid": "db68fa20-8336-4a8c-8557-a6ac7abec52e",
            "url": "http://export.hotosm.org/api/formats/kml",
            "slug": "kml",
            "name": "KML Format",
            "description": "Google Earth KMZ"
        },
        ...
    ],
    "configurations": [],
    "published": false,
    "feature_save": false,
    "feature_pub": false,
    "region": {
        "uid": "c5d55b6e-73c0-4c0d-87af-c4c74afb6a15",
        "name": "Africa",
        "description": "African region",
        "url": "http://export.hotosm.org/api/regions/c5d55b6e-73c0-4c0d-87af-c4c74afb6a15"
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
        ...
    ]
}
```

###Run API

**Get** `/api/runs?job_uid=a_job_uid`

Provides an endpoint for querying export runs. 

```json
[
    {
        uid: "ec6e8d9c-8504-4c21-aa0d-34c063693e00",
        url: "http://export.hotosm.org/api/runs/ec6e8d9c-8504-4c21-aa0d-34c063693e00.json",
        started_at: "2015-10-20T09:07:39.642921Z",
        finished_at: "2015-10-20T09:08:29.829Z",
        duration: "0:00:50.186577",
        user: "wulankhairunisa",
        status: "COMPLETED",
        job: {
        uid: "94790b13-ef9f-4b87-b283-c5a00d97241d",
        name: "Pondok Cabe Udik",
        description: "Pamulang",
        url: "http://export.hotosm.org/api/jobs/94790b13-ef9f-4b87-b283-c5a00d97241d.json",
        extent: {
            type: "Feature",
            properties: {
            uid: "94790b13-ef9f-4b87-b283-c5a00d97241d",
            name: "Pondok Cabe Udik"
        },
        geometry: {
            type: "Polygon",
            coordinates: [
                    [
                        [
                        106.747799,
                        -6.349379
                        ],
                        [
                        106.747799,
                        -6.345113
                        ],
                        [
                        106.752048,
                        -6.345113
                        ],
                        [
                        106.752048,
                        -6.349379
                        ],
                        [
                        106.747799,
                        -6.349379
                        ]
                    ]
                ]
            }
        }
    },
    tasks: [
            {
                uid: "6e49eaea-afc7-4154-b67e-0edff3cc733c",
                url: "http://export.hotosm.org/api/tasks/6e49eaea-afc7-4154-b67e-0edff3cc733c.json",
                name: "OSMConf",
                status: "SUCCESS",
                started_at: "2015-10-20T09:07:40.090Z",
                finished_at: "2015-10-20T09:07:40.288Z",
                duration: "0:00:00.197230",
                result: {
                    filename: "pondok_cabe_udik.ini",
                    size: "0.001 MB",
                    url: "http://export.hotosm.org/downloads/ec6e8d9c-8504-4c21-aa0d-34c063693e00/pondok_cabe_udik.ini"
                },
                errors: [ ]
            },
            {
                uid: "09642230-c888-471c-8838-38ea7026c57a",
                url: "http://export.hotosm.org/api/tasks/09642230-c888-471c-8838-38ea7026c57a.json",
                name: "OverpassQuery",
                status: "SUCCESS",
                started_at: "2015-10-20T09:07:40.542Z",
                finished_at: "2015-10-20T09:07:42.029Z",
                duration: "0:00:01.486584",
                result: {
                filename: "pondok_cabe_udik.osm",
                size: "0.060 MB",
                url: "http://export.hotosm.org/downloads/ec6e8d9c-8504-4c21-aa0d-34c063693e00/pondok_cabe_udik.osm"
                },
                errors: [ ]
            },
            {
                uid: "11efdd53-00ad-4f1e-8866-65a5870e4e76",
                url: "http://export.hotosm.org/api/tasks/11efdd53-00ad-4f1e-8866-65a5870e4e76.json",
                name: "OSM2PBF",
                status: "SUCCESS",
                started_at: "2015-10-20T09:07:43.518Z",
                finished_at: "2015-10-20T09:07:44.163Z",
                duration: "0:00:00.644521",
                result: {
                filename: "pondok_cabe_udik.pbf",
                size: "0.004 MB",
                url: "http://export.hotosm.org/downloads/ec6e8d9c-8504-4c21-aa0d-34c063693e00/pondok_cabe_udik.pbf"
                },
                errors: [ ]
            },
            {
                uid: "a921dbc0-88a7-4c71-a579-9ef2bdc4e3b5",
                url: "http://export.hotosm.org/api/tasks/a921dbc0-88a7-4c71-a579-9ef2bdc4e3b5.json",
                name: "OSMSchema",
                status: "SUCCESS",
                started_at: "2015-10-20T09:07:44.361Z",
                finished_at: "2015-10-20T09:08:19.764Z",
                duration: "0:00:35.402822",
                result: {
                filename: "pondok_cabe_udik.sqlite",
                size: "4.252 MB",
                url: "http://export.hotosm.org/downloads/ec6e8d9c-8504-4c21-aa0d-34c063693e00/pondok_cabe_udik.sqlite"
                },
                errors: [ ]
            },
            {
                uid: "69aad8d6-19d8-4461-867d-8d8201dd913a",
                url: "http://export.hotosm.org/api/tasks/69aad8d6-19d8-4461-867d-8d8201dd913a.json",
                name: "Default Shapefile Export",
                status: "SUCCESS",
                started_at: "2015-10-20T09:08:19.991Z",
                finished_at: "2015-10-20T09:08:20.321Z",
                duration: "0:00:00.329813",
                result: {
                filename: "pondok_cabe_udik_shp.zip",
                size: "0.013 MB",
                url: "http://export.hotosm.org/downloads/ec6e8d9c-8504-4c21-aa0d-34c063693e00/pondok_cabe_udik_shp.zip"
                },
                errors: [ ]
            },
            {
                uid: "382e8705-32d7-4d7f-9962-d411293cd230",
                url: "http://export.hotosm.org/api/tasks/382e8705-32d7-4d7f-9962-d411293cd230.json",
                name: "Thematic Shapefile Export",
                status: "SUCCESS",
                started_at: "2015-10-20T09:08:20.212Z",
                finished_at: "2015-10-20T09:08:25.730Z",
                duration: "0:00:05.518228",
                result: {
                filename: "pondok_cabe_udik_thematic_shp.zip",
                size: "0.010 MB",
                url: "http://export.hotosm.org/downloads/ec6e8d9c-8504-4c21-aa0d-34c063693e00/pondok_cabe_udik_thematic_shp.zip"
                },
                errors: [ ]
            }
        ]
    }
]
```