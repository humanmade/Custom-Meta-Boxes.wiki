Radio option fields. Allows an author to select one option using radio inputs.

![Radio Field](https://f.cloud.github.com/assets/494927/369479/5e24c972-a2d8-11e2-995c-92565bcafee9.png)

## Args

* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'radio' (string) (required)
* **options** (array)  (required) Array key is input value, Array value is input label
* **desc** (string) Field description. Displayed below label.
* **repeatable** bool
* **cols** int [1-12]

## Example Usage

	array( 
		'id'      => 'example-field-text', 
		'type'    => 'radio', 
		'options' => array( 
			'option-1' => 'Option 1', 
			'option-2' => 'Option 2'
		)
	),