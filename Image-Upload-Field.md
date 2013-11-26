Use this field to create allow image uploads. 

This field supports drag-drop uploads - by dragging an image file into the field, it is uploaded automatically.

Note: this field only allows uploading new images. It does not support selecting an existing image from the media library.

The value saved is the attachment id.

![Image Upload Field](https://f.cloud.github.com/assets/494927/369477/5e1e89ea-a2d8-11e2-9906-32345fe4dbfa.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'image' (required)

### Field Specific Args
* **size** (string) (optional) - Set display size and crop within the metabox
    * Example: 'height=100&width=100&crop=1'
* **show_size** (bool) (optional) - Display size dimensions in an empty image field.

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example-field-image', 
		'name' => 'An image input', 
		'type' => 'image', 
	),