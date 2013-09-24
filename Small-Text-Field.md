A simple text input field

![Small text field](https://f.cloud.github.com/assets/494927/368478/3d727ad8-a2c1-11e2-8ff0-b4f7918e316a.png)

## Args

### Required Args
* **id** (string) (required)
* **type** (string) 'text_small' (required)
* **name** (string) (required) Field display name. Used as field label.

### Optional Args
* **desc** (string) Field description. Displayed below label.
* **repeatable** (bool) see [Repeatable Fields](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Repeatable-Fields)
* **readonly** (bool) Prevent authors editing this field
* **default** (string) Set a default value
* **cols** (int) [1-12]

## Example  Usage

	array( 
		'id'   => 'example-field-text-small', 
		'name' => 'A small text input', 
		'type' => 'text_small', 
	),