Radio option fields. Allows an author to select one option using radio inputs.

![radio](https://cloud.githubusercontent.com/assets/1039236/5246596/d1ccc934-7990-11e4-9f07-f57b076f4fd0.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'radio' (string) (required)

### Field Specific Args
* **options** (array) (required) Array key is input value, Array value is input label

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'      => 'example-field-radio', 
		'type'    => 'radio', 
		'options' => array( 
			'option-1' => 'Option 1', 
			'option-2' => 'Option 2'
		)
	),