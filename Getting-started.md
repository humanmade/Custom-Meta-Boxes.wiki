## Example Code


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
