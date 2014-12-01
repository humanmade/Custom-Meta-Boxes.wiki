A Date field. 

JQuery UI datepicker is used when selecting dates.

Data is stored as a string in the format MM/DD/YYYY. For dates stored as a unix timestamp, use the[ field date_unix](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Date-unix-field)

![date](https://cloud.githubusercontent.com/assets/1039236/5246588/d16815ca-7990-11e4-8712-1b7e70f23111.png)

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'date' (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example-field-date', 
		'name' => 'A date field', 
		'type' => 'date', 
	),