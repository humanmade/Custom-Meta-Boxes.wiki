Include the custom-meta-boxes.php framework file. 

### To include as part of your theme
* Add the CMB directory to your theme directory.
* Include the `custom-meta-boxes.php` file. See example usage below.

        // Add to functions.php.
        add require_once( 'Custom-Meta-Boxes/custom-meta-boxes.php' );

### Add as an MU Plugin
  * [For more information on MU plugins, refer to the WordPress Codex](http://codex.wordpress.org/Must_Use_Plugins)

### Add your meta boxes.
* [Filter `cmb_meta_boxes` to add your own meta boxes.](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Create-a-Meta-Box)