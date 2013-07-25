A Group is a field that can contain other fields.

Pass an array of fields to the group. This is in the same format as when creating ungrouped fields.

Data for grouped fields are stored as serialized data on the group post meta entry.

*Note* Grouped field data cannot be used when doing a database query.
*Note* Nested groups is not supported.


## Args

* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field group title.
* **type** 'group' (string) (required)
* **fields** (array) Group fields. An array of fields.
* **desc** (string) Field description. Displayed below group title.
* **repeatable** (bool)
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-group', 
		'name' => 'A Group', 
		'type' => 'group',
		'fields' => $fields // An array of fields. 
	),