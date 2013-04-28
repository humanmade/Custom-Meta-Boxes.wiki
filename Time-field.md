A Time field. 

JavaScript timepicker is used for selecting the time.

Data is stored as a string in the format H:i A

![Time Field](https://f.cloud.github.com/assets/494927/369485/5e4184fe-a2d8-11e2-8283-9d2012616364.png)

## Args

* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'text' (string) (required)
* **desc** (string) Field description. Displayed below label.
* **repeatable** (bool)
* **cols** (int) [1-12]

## Example Usage

	array( 
		'id'   => 'example-field-data', 
		'name' => 'A date field', 
		'type' => 'date', 
	),