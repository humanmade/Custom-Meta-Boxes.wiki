A Group is a field that can contain other fields.

Data for grouped fields are stored as serialized data on the group post meta entry.

*Note* Grouped field data cannot be used when doing a database query.


## Example Usage

	array( 
		'id'   => 'example-group', 
		'name' => 'A Group', 
		'type' => 'group',
		'fields' => $fields // An array of fields. 
	),