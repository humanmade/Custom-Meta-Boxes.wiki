A WYSIWYG editor field.

![WYSIWYG Field](https://f.cloud.github.com/assets/494927/369487/5e4192f0-a2d8-11e2-8c87-2599f912f67a.png)

## Args

### Required args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'wysiwyg' (string) (required)

### Field Specific Args
* **options** (array) (optional) wp_editor settings. [See WordPress codex](http://codex.wordpress.org/Function_Reference/wp_editor).

### Optional Args
* **desc** (string) Field description. Displayed below label.
* **repeatable** (bool) see [Repeatable Fields](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Repeatable-Fields)
* **readonly** (bool) Prevent authors editing this field value.
* **default** (string) Set a default value 
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-wysiwyg', 
		'name' => 'A WYSIWYG editor field', 
		'type' => 'wysiwyg',
		'options' => array(
			'textarea_rows' => '5'
		)

	),