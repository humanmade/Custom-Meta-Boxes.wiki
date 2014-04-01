A textarea field

![Textarea Field](https://f.cloud.github.com/assets/494927/369484/5e3514f8-a2d8-11e2-939e-ef820c441aea.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'textarea' (string) (required)

### Field Specific Args
* **rows** (int) (optional) - The amount of rows the textarea should have - used to adjust the height.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example-field-textarea', 
		'name' => 'A textarea field', 
		'type' => 'textarea',
		'rows' => 6,
	) 
