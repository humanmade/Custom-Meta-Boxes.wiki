A select field. Options can be set manually by passing an array of option value => option name.

![Select Field](https://f.cloud.github.com/assets/494927/369482/5e314332-a2d8-11e2-8f92-4ad2371877c7.png)

Uses [Select2](http://ivaynberg.github.io/select2/), a jQuery based replacement for select boxes.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'select' (required)

### Field Specific Args
* **options** (array) (required) - option_value => Option Name
* **allow_none** (bool) (optional) Enable option for 'none'.
* **multiple** (bool) (optional) Enable multi select.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'      => 'example-field-select', 
		'name'    => 'Select Field', 
		'type'    => 'select', 
		'options' => array(
			'option-1' => 'Option 1',
			'option-2' => 'Option 2',
			'option-3' => 'Option 3',
		)
	),