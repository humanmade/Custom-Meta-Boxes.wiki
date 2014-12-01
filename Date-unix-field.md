A Unix Date field. 

JQuery UI datepicker is used when selecting dates.

Data is stored as a string as a unix timestamp.

![date_unix](https://cloud.githubusercontent.com/assets/1039236/5246589/d175c544-7990-11e4-8860-6fbc9244c425.png)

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