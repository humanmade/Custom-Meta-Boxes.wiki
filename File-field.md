A file input field. Upload files, or select from the media library.

The value saved is the attachment id.

![file](https://cloud.githubusercontent.com/assets/1039236/5246592/d19dc9f4-7990-11e4-85ce-75d57d164927.png)

## Args

### Requried Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'file' (required)

### Field Specific Args

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example-field-file', 
		'name' => 'A file input', 
		'type' => 'file', 
	),