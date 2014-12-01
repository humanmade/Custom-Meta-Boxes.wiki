A WYSIWYG editor field.

![wysiwyg](https://cloud.githubusercontent.com/assets/1039236/5246606/d24b4854-7990-11e4-9d6e-fad1836c71ab.png)

## Args

### Required args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'wysiwyg' (string) (required)

### Field Specific Args
* **options** (array) (optional) wp_editor settings. [See WordPress codex](http://codex.wordpress.org/Function_Reference/wp_editor).

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array(
		'id'   => 'example-field-wysiwyg',
		'name' => 'A WYSIWYG editor field',
		'type' => 'wysiwyg',
		'options' => array(
			'textarea_rows' => 5
		)

	),


## Using WYSIWYG field data in your theme

The data is stored using double line breaks instead of paragraph tags - similar to the way WordPress handles the post content. When outputting the data, typically you would want to convert these line breaks to paragraph tags. Use the WordPress function [<code>wpautop</code>](http://codex.wordpress.org/Function_Reference/wpautop) to do this.

    // Note 3rd param is false to retrieve all meta entries with the same key (Default is false)
    $field_data = get_post_meta( get_the_id(), 'example-field-wysiwyg', false );

    echo wpautop( $content );
