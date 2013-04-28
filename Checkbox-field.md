A single checkbox field.

![Checkbok Field](https://f.cloud.github.com/assets/494927/369474/5ded83fe-a2d8-11e2-9d99-e711fddaf64f.png)

## Args

* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **desc** (string) Field description. Displayed below label.
* **type** 'checkbox' (string) (required)
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-checkbox', 
		'name' => 'Checkbox label', 
		'type' => 'checkbox', 
	),