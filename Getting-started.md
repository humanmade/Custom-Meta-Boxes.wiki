Creating a meta box.

## Available Args

* **id** (string) (required) HTML 'id' attribute of the meta box.
* **title** (string) (required) Title of the edit screen section, visible to user
* **pages** (string) (required) The type of Write screen on which to show the meta box (eg 'post', 'page')
* **fields** (array) (required) An array of fields that will be added to the meta box.
* **context** (string) (optional) The part of the page where the edit screen section should be shown ('normal', 'advanced', or 'side'). Default: 'advanced'
* **priority** (string) (optional) The priority within the context where the boxes should show ('high', 'core', 'default' or 'low')

## Example Code

		array(
			'title' => 'CMB Test - all fields',
			'pages' => 'post',
			'context'    => 'normal',
			'priority'   => 'high',
			'fields' => $fields
		);

		return $meta_boxes;

	}