A Time field. 

JavaScript timepicker is used for selecting the time.

Data is stored as a string in the format H:i A

![time](https://cloud.githubusercontent.com/assets/1039236/5246603/d22efc8a-7990-11e4-8de9-13bebc8a63dc.png)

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