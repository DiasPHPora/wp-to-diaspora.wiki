## Constants
Can be set in `wp-config.php`

### **`WP2D_ENC_KEY`** (since 2.2.0)

```php
// Use your own custom value!
define( 'WP2D_ENC_KEY', 'eGeiCaiN5aiweuyaXiegh5Ahjaigee8Ezurija2iabeo1le2thooW9zahboh5uej' );
```

Diaspora password will be saved in the database encrypted with this key, instead of the WP-internal `AUTH_KEY`.

**Note:** If this key is defined before upgrading to 2.2.0, your password will be upgraded, else it needs to be re-entered.

