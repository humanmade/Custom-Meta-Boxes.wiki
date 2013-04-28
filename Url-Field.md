A URL Field.

![URL Field](https://f.cloud.github.com/assets/494927/368632/b43b92be-a2c4-11e2-9f59-582736910ef7.png)

## Args

Some arguments are required, some are optional

* **id** string (required)
* **desc** (string) Field description. Displayed below label.
* **type** 'text_url' (required)
* **desc** (string) Field description. Displayed below label.
* **repeatable** bool
* **cols** int [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-url', 
		'name' => 'A URL input', 
		'type' => 'text_url', 
	),