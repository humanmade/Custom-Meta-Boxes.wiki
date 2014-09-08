Google Map location field

**Note** When using this field you must comply with the terms of the google maps API licence.

![](https://cloud.githubusercontent.com/assets/494927/4183006/f68d7d0a-3736-11e4-8ded-322abc65992f.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'text' (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array(
		'id'   => 'example-field-gmap',
		'name' => 'Location - using google maps.',
		'type' => 'gmap',
	),
