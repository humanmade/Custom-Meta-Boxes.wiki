A Unix Date field. 

JQuery UI datepicker is used when selecting dates.

Data is stored as a string as a unix timestamp.

![Date Field](https://f.cloud.github.com/assets/494927/369475/5e033014-a2d8-11e2-9e51-b4f1fa573ea0.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'date_unix' (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example-field-date-unix', 
		'name' => 'A unix date field', 
		'type' => 'date_unix', 
	),