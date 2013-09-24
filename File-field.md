A file input field. Upload files, or select from the media library.

The value saved is the attachment id.

![File Field](https://f.cloud.github.com/assets/494927/369478/5e1e88dc-a2d8-11e2-8a86-46477aa61a3e.png)

## Args

### Requried Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'file' (required)

### Field Specific Args

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/misc-optional-args)

## Example Usage

	array( 
		'id'   => 'example-field-file', 
		'name' => 'A file input', 
		'type' => 'file', 
	),