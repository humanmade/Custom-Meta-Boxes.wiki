A textarea field for code

![Textarea Code Field](https://f.cloud.github.com/assets/494927/369483/5e3462c4-a2d8-11e2-9112-f8cc4402a510.png)

## Args

* **id** (string) (required)
* **type** 'textarea_code' (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **desc** (string) Field description. Displayed below label.
* **repeatable** (bool)
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-textarea-code', 
		'name' => 'A code textarea field', 
		'type' => 'textarea', 
	)