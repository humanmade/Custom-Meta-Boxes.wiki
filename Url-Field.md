A URL Field.

![url](https://cloud.githubusercontent.com/assets/1039236/5246605/d23859a6-7990-11e4-9df6-6064dd37e5c3.png)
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