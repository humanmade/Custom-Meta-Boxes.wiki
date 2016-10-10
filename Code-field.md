A textarea field for code

![textarea_code](https://cloud.githubusercontent.com/assets/1039236/5246602/d20cca16-7990-11e4-8dbb-9dd23685dd6b.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'textarea_code' (string) (required)

### Field Specific Args
* **rows** (int) (optional) - The amount of rows the textarea code field should have - used to adjust the height.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example-field-textarea-code', 
		'name' => 'A code textarea field', 
		'type' => 'textarea_code', 
                'rows' => 6,
	)