Google Map location field

**Note** When using this field you must comply with the terms of the google maps API licence.

![gmap](https://cloud.githubusercontent.com/assets/1039236/5246593/d1a8d54c-7990-11e4-9ee6-23050a3e2819.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'gmap' (string) (required)
* **google_api_key** (string) (required) Google API key matched to your site. Map will not load without this.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array(
		'id'   => 'example-field-gmap',
		'name' => 'Location - using google maps.',
		'type' => 'gmap',
	),
