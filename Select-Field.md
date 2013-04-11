A select field. Options can be set manually by passing an array of option value => option name.

![Select Field](https://f.cloud.github.com/assets/494927/369482/5e314332-a2d8-11e2-8f92-4ad2371877c7.png)

## Args

* **id** string (required)
* **type** 'text' (required)
* **options** array (required) - option_value => Option Name
* **repeatable** bool
* **cols** int [1-12]

## Example Usage

	array( 
		'id'      => 'example-field-text', 
		'name'    => 'A simple text input', 
		'type'    => 'select', 
		'options' => array(
			'option-1' => 'Option 1',
			'option-2' => 'Option 2',
			'option-3' => 'Option 3',
		)
	),