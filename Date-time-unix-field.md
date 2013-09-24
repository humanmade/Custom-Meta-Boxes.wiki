A Unix Date & Time field. 

JQuery UI datepicker is used when selecting dates.

Data is stored as a unix timestamp.

![Date Time Field](https://f.cloud.github.com/assets/494927/369476/5e1a8e26-a2d8-11e2-9876-da6c92d186bf.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'datetime_unix' (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/misc-optional-args)

## Example Usage

	array( 
		'id'   => 'example-field-datetime', 
		'name' => 'A unix date and time field', 
		'type' => 'datetime_unix', 
	),