WP to diaspora* provides some filters to change it's default style.

The examples above use markdown syntax inside sprintf function, but HTML can also be used.

### Title filter
This filter changes the title, included in the beginning of your diaspora* post.

Usage:
```php
add_filter( 'wp2d_title_filter', 
            function( $default, $link, $title ) {
                return sprintf('[**%2$s**](%1$s %1$s")', 
                    $link, $title );
            }, 10, 3 );
```

### "Originally posted at" link filter
This filter changes the link to the original post included in the end of your diaspora* post.

Usage:
```php
add_filter( 'wp2d_posted_at_link_filter', 
            function( $default, $text, $link, $title, $linktitle ) {
                return sprintf('%1$s [%2$s](%2$s "%3$s")', 
                    $text, $link, $linktitle );
            }, 10, 5 );
```

### Shortcodes filter
This filter controls which shortcodes are allowed in your diaspora* posts.

Usage example: allow the shortcode ```foobar```
```php
add_filter( 'wp2d_shortcodes_filter', 
            function( $shortcodes ) {
                array_push( $shortcodes, 'foobar' );
                return $shortcodes;
            }, 10, 1 );
```

### Content filters filter
This filter manages the filters added to ```the_content```.

Usage example: allow the 'foobar' filter to be applied when posting to diaspora*.
```php
add_filter( 'wp2d_content_filters_filter', 
            function( $filters ) {
                array_push( $filters, 'foobar' );
                return $filters;
            }, 10, 1 );
```