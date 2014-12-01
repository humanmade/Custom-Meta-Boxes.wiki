A textarea field

![textarea](https://cloud.githubusercontent.com/assets/1039236/5246601/d205ed7c-7990-11e4-9d45-0c10acdfb7ef.png)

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
