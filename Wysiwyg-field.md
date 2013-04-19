A WYSIWYG editor field.

*Note: WYSIWYG fields are not currently compatable with repeatable fields and repeatable groups.*

![WYSIWYG Field](https://f.cloud.github.com/assets/494927/369487/5e4192f0-a2d8-11e2-8c87-2599f912f67a.png)

## Args

* **id** (string) (required)
* **type** 'wysiwyg' (string) (required)
* **options** (array) wp_editor settings. [See WordPress codex](http://codex.wordpress.org/Function_Reference/wp_editor).
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-wysiwyg', 
		'name' => 'A WYSIWYG editor field', 
		'type' => 'wysiwyg', 
	),