WP to diaspora* provides some filters to change it's default style.

### Title filter
This filter changes the title added at the beginning of your diaspora* post.

Usage:
```php
add_filter( 'wp2d_title_filter',
            function( $default, $title, $permalink ) {
                return sprintf( '<strong><a href="%2$s" title="%2$s">%1$s</a></strong>',
                    $title, $permalink );
            }, 10, 3 );
```

### "Originally posted at" link filter
This filter changes the link to the original post added at the end of your diaspora* post.

Usage:
```php
add_filter( 'wp2d_posted_at_link_filter',
            function( $default, $text, $permalink, $title ) {
                return sprintf( '%1$s <a href="%2$s" title="%3$s">%2$s</a>',
                    $text, $permalink, $title );
            }, 10, 4 );
```

### Captions filter
This filter changes the style of captions in your post.

Usage:
```php
add_filter( 'wp2d_image_caption',
            function( $default, $caption ) {
                return sprintf( '<blockquote>%s</blockquote>',  $caption );
            }, 10, 2 );
```

### Shortcodes filter
This filter controls which shortcodes are allowed in your diaspora* posts.

Usage example: allow the shortcode `foobar`
```php
add_filter( 'wp2d_shortcodes_filter',
            function( $shortcodes ) {
                array_push( $shortcodes, 'foobar' );
                return $shortcodes;
            }, 10, 1 );
```

### Content filters filter
This filter manages the filters added to `the_content`.

Usage example: apply the `foobar` filter to the post content.
```php
add_filter( 'wp2d_content_filters_filter',
            function( $filters ) {
                array_push( $filters, 'foobar' );
                return $filters;
            }, 10, 1 );
```