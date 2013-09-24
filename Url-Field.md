A URL Field.

![URL Field](https://f.cloud.github.com/assets/494927/368632/b43b92be-a2c4-11e2-9f59-582736910ef7.png)

## Args

Some arguments are required, some are optional

### Required Args
* **id** string (required)
* **type** 'text_url' (required)
* **name** (string) (required) Field display name. Used as field label.

### Optional Args
* **desc** (string) Field description. Displayed below label.
* **repeatable** (bool) see [Repeatable Fields](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Repeatable-Fields)
* **readonly** (bool) Prevent authors editing this field
* **default** (string) Set a default value
* **cols** int [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-url', 
		'name' => 'A URL input', 
		'type' => 'text_url', 
	),