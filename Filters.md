WP to diaspora* provides some filters to change it's default style.

### Title filter
This filter changes the title, included in the beginning of your diaspora* post.

Usage example: for a ```<h3>``` title ```</h3>```,
```
add_filter( 'wp2d_title_filter', 
            function( $default, $link, $title ) {
                return sprintf('<p><h3><a href="%2$s" title="%1$s">%2$s</a></h3></p>', 
                    $link,
                    $title );
            }, 10, 3 );
```

### "Originally posted at" link filter
This filter changes the link to the original post included in the end of your diaspora* post.

Usage:
```
add_filter( 'wp2d_posted_at_link_filter', 
            function( $default, $text, $link, $title, $linktitle ) {
                return sprintf('%1$s [%2$s](%2$s "%3$s")', 
                    $text, $link, $linktitle );
            }, 10, 5 );
```
