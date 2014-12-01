A Unix Date & Time field. 

JQuery UI datepicker is used when selecting dates.

Data is stored as a unix timestamp.

![datetime_unix_date](https://cloud.githubusercontent.com/assets/1039236/5246590/d17c03c8-7990-11e4-98e5-88335f1fb827.png)
![datetime_unix_time](https://cloud.githubusercontent.com/assets/1039236/5246591/d196692a-7990-11e4-98e5-666dd3fc781e.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'datetime_unix' (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example-field-datetime', 
		'name' => 'A unix date and time field', 
		'type' => 'datetime_unix', 
	),