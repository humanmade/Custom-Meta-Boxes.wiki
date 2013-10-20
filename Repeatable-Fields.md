A repeatable field allows you to add multiple values for a single field.

To create a repeatable field, add `'repeatable' => true` to the field args.

Any field can be made repeatable.

Repeatable fields are stored as separate meta entries using the same meta key.

When using `repeatable` you can also set `repeatable_max` to restrict the number of repeatable fields that can be created.

## Example Usage

	array(
		'id'             => 'example-field-text',
		'name'           => 'A simple text input',
		'type'           => 'text',
		'repeatable'     => true,
		'repeatable_max' => 5
	),

## Using repeatable field data in your theme

    // Note that the 3rd param is false to retrieve all meta entries with the same key (This is false by default)
    $field_data = get_post_meta( get_the_id(), 'example_repeatable_field', false );

    foreach ( $field_data as $single_field )
        echo $single_field;