# Release Notes
## 1.8.0 - Released March 23, 2018

There are two big features in this release.

1. I have personally tested and added support for **all 101 StudioPress child themes**. While most themes have always worked with this plugin, a few had moved the page title so required theme-specific code to be compatible. Genesis Title Toggle now works with Academy Pro, Business Pro, Centric, Interior Pro, Showcase Pro, and Studio Pro.
2. Custom themes can now easily add support for Genesis Title Toggle if they move the page title. See [Integrating with a custom theme](#integrating-with-a-custom-theme) below for more information.

If you find any issues, please report them in the [GitHub issues tab](https://github.com/billerickson/Genesis-Title-Toggle/issues) or [WordPress.org support forum](https://wordpress.org/support/plugin/genesis-title-toggle).



# Customization
## Use on Posts or Custom Post Types

Genesis Title Toggle only applies to pages by default. You can enable it for posts or other custom post types using the `be_title_toggle_post_types` filter.

### Example

```php
/**
 * Add Genesis Title Toggle to Posts
 *
 * @see https://www.billerickson.net/code/genesis-title-toggle-for-posts
 * @author Bill Erickson
 *
 * @param array $post_types
 * @return array
 */
function be_title_toggle_on_posts( $post_types ) {
  $post_types[] = 'post';
  return $post_types;
}
add_filter( 'be_title_toggle_post_types', 'be_title_toggle_on_posts' );
```

## Integrating with a custom theme

If your theme moves the location of the page title, you'll need to add some code to tell Genesis Title Toggle where it is and how to remove it.

Use the `be_title_toggle_remove` hook to run code when the title should be disabled. You can review [these examples](https://github.com/billerickson/Genesis-Title-Toggle/blob/master/genesis-title-toggle.php#L366-L405) of customizations we've made for specific StudioPress themes.

### Example

Let's say your theme removes the standard page title and adds a "page header" below the site header, like this:

```php
/**
 * Page Header 
 *
 */
function be_page_header() {
	if( ! is_page() )
		return;

	// Remove default page header 
	remove_action( 'genesis_entry_header', 'genesis_do_post_title' );

	// Add our custom page header
 	echo '<div class="page-header"><div class="wrap">';
	genesis_do_post_title();
	echo '</div></div>';
}
add_action( 'genesis_after_header', 'be_page_header' );
```

When someone clicks "Hide Title", you expect this page header to be removed. Add the following to your child theme:

```php
/**
 * Integrate with Genesis Title Toggle
 *
 * @see https://www.billerickson.net/code/genesis-title-toggle-theme-integration
 * @author Bill Erickson
 */
function be_integrate_genesis_title_toggle() {
	remove_action( 'genesis_after_header', 'be_page_header' );
}
add_action( 'be_title_toggle_remove', 'be_integrate_genesis_title_toggle' );
```