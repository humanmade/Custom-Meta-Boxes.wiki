A select field. You can manually set available options.

![Select Field](https://f.cloud.github.com/assets/494927/369482/5e314332-a2d8-11e2-8f92-4ad2371877c7.png)

## Args

* **id** string (required)
* **type** 'text' (required)
* **repeatable** bool
* **options** array. Array value is displayed and Array key is used as value.
* **cols** int [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-text', 
		'name' => 'A simple text input', 
		'type' => 'select', 
	),