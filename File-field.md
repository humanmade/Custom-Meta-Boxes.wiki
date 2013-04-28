A file input field. Upload files, or select from the media library.

The value saved is the attachment id.

![File Field](https://f.cloud.github.com/assets/494927/369478/5e1e88dc-a2d8-11e2-8a86-46477aa61a3e.png)

## Args

* **id** string (required)
* **type** 'file' (required)
* **name** (string) Field display name. Used as field label.
* **desc** (string) Field description. Displayed below label.
* **repeatable** bool
* **cols** int [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-file', 
		'name' => 'A file input', 
		'type' => 'file', 
	),