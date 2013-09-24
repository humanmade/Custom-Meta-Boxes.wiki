Use this field to create allow image uploads. 

This field supports drag-drop uploads - by dragging an image file into the field, it is uploaded automatically.

Note: this field only allows uploading new images. It does not support selecting an existing image from the media library.

The value saved is the attachment id.

Size argument: set field size. This is the size of the field when displayed in the meta box. eg 'height=100&width=100&crop=1'

![Image Upload Field](https://f.cloud.github.com/assets/494927/369477/5e1e89ea-a2d8-11e2-9906-32345fe4dbfa.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'image' (required)

### Field Specific Args
* **size** (string) (optional)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/misc-optional-args)

## Example Usage

	array( 
		'id'   => 'example-field-image', 
		'name' => 'A image input', 
		'type' => 'image', 
	),