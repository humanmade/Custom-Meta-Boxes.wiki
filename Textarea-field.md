A textarea field

![Textarea Field](https://f.cloud.github.com/assets/494927/369484/5e3514f8-a2d8-11e2-939e-ef820c441aea.png)

## Args

* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'textarea' (string) (required)
* **desc** (string) Field description. Displayed below label.
* **repeatable** (bool)
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-textarea', 
		'name' => 'A textarea field', 
		'type' => 'textarea', 
	)