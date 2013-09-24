A Time field. 

JavaScript timepicker is used for selecting the time.

Data is stored as a string in the format H:i A

![Time Field](https://f.cloud.github.com/assets/494927/369485/5e4184fe-a2d8-11e2-8283-9d2012616364.png)

## Args

* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'time' (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'   => 'example-field-time', 
		'name' => 'A time field', 
		'type' => 'time', 
	),