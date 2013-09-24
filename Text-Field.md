A simple text input field

![Text Field](https://f.cloud.github.com/assets/494927/368477/3bc9b674-a2c1-11e2-89b3-022be09dd922.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'text' (string) (required)

### Optional Args
* **desc** (string) Field description. Displayed below label.
* **repeatable** (bool) see [Repeatable Fields](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Repeatable-Fields)
* **readonly** (bool) Prevent authors editing this field value.
* **default** (string) Set a default value 
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-text', 
		'name' => 'A simple text input', 
		'type' => 'text', 
	),