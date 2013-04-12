Getting Started

	add_filter( 'cmb_meta_boxes', 'cmb_sample_metaboxes' );

	function cmb_sample_metaboxes( array $meta_boxes ) {

		$meta_boxes[] = array(
			'title' => 'CMB Test - all fields',
			'pages' => 'post',
			'context'    => 'normal',
			'priority'   => 'high',
			'show_names' => true,
			'fields' => $fields
		);

		return $meta_boxes;

	}

Available Field Types

* [Text Field](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Text-Field)
* [Small Text Field](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Small-Text-Field)
* [URL Field](https://github.com/humanmade/Custom-Meta-Boxes/wiki/URL-Field)
* [Select Field](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Select-Field)
* [Taxonomy Select](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Taxonomy-Select-Field)
* [Post Select](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Post-Select-Field)
* [File Field](https://github.com/humanmade/Custom-Meta-Boxes/wiki/File-Field)
* [Image Upload Field](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Image-Upload-Field)
* [Group](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Group-Field)

Advanced tutorials:

1. [Adding your own field types](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Adding-your-own-field-types)