A Unix Date & Time field. 

JQuery UI datepicker is used when selecting dates.

Data is stored as a unix timestamp.

![Date Time Field](https://f.cloud.github.com/assets/494927/369476/5e1a8e26-a2d8-11e2-9876-da6c92d186bf.png)

## Args

* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'datetime_unix' (string) (required)
* **desc** (string) Field description. Displayed below label.
* **repeatable** (bool)
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-datetime', 
		'name' => 'A unix date and time field', 
		'type' => 'datetime_unix', 
	),