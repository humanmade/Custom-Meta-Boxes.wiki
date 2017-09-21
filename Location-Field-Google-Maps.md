Google Map location field

**Note** When using this field you must comply with the terms of the google maps API licence.

![gmap](https://cloud.githubusercontent.com/assets/1039236/5246593/d1a8d54c-7990-11e4-9ee6-23050a3e2819.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'gmap' (string) (required)
* **google_api_key** (string) (required) Google API key matched to your site. Map will not load without this.

### Field Specific Args
* **field_width** (string) (optional) Width of the map.
* **field_height** (string) (optional) Height of the map.
* **default_lat** (string) (optional) Default marker location latitude.
* **default_long** (string) (optional) Default marker location longitude.
* **default_zoom** (string) (optional) Initial map [zoom](https://developers.google.com/maps/documentation/javascript/tutorial#zoom-levels) level.
* **string-marker-title** (string) (optional) Marker title, show on hover.
* **string-gmaps-api-no-loaded** (string) (optional) Message displayed if Google Maps API could not be loaded.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array(
		'id'   => 'example-field-gmap',
		'name' => 'Location - using google maps.',
		'type' => 'gmap',
	),