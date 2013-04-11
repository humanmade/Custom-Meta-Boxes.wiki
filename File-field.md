A file input field. Upload files, or select from the media library.

The value saved is the attachment id.

![File Field](https://f.cloud.github.com/assets/494927/368590/791f106c-a2c3-11e2-9bb3-9c0b4629a00e.png)

## Args

* **id** string (required)
* **type** 'text' (required)
* **repeatable** bool
* **readonly** bool
* **cols** int [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-text', 
		'name' => 'A simple text input', 
		'type' => 'text', 
	),