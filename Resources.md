##Resources

See [Plugin Resources](https://github.com/ar-to/Wordpress-Plugin/wiki/Resources) for more info if needed.

[Bootstrap](http://getbootstrap.com)

Additional Tutorials
 - Videos:
[LearnMoreCode tutorial](https://www.youtube.com/watch?v=k7olvEeBM2I&index=3&list=PLpcSpRrAaOaqMA4RdhSnnNcaqOVpX7qi5), [Sunset Theme Tutorial](https://www.youtube.com/playlist?list=PLriKzYyLb28kpEnFFi9_vJWPf5-_7d3rX)
 - [Sunset Theme Tutorial repository](https://github.com/Alecaddd/Sunset-theme)

General Wordpress Reference:
 - [developer.wordpress.org](https://developer.wordpress.org/reference/)

Theme Development:
 - [Wordpress Codex](https://codex.wordpress.org/Theme_Development)

Template Files:
 - [developer.wordpress.org](https://developer.wordpress.org/themes/basics/template-files/)

Template Tags:
 - [developer.wordpress.org](https://developer.wordpress.org/themes/basics/template-tags/)
 - [Wordpress Codex](https://codex.wordpress.org/Template_Tags)

Useful Tutorials Online:
 - Tania Rascia Articles
  - [Article 1](https://www.taniarascia.com/developing-a-wordpress-theme-from-scratch/)
  - [Article 2](https://www.taniarascia.com/wordpress-from-scratch-part-two/)

Loop & Loop template tags 
 - [developer.wordpress.org](https://developer.wordpress.org/themes/basics/the-loop/)
 - [WpBeginner](http://www.wpbeginner.com/wp-themes/how-to-display-any-number-of-posts-in-a-wordpress-loop/)

Post Formats
 - [Wordpress Codex](https://codex.wordpress.org/Post_Formats)

Pagination
 - [Wordpress Codex](https://codex.wordpress.org/Pagination)

Get directories:

```php
  <?php echo get_stylesheet_directory_uri(); ?>/css<br>
    <?php echo get_template_directory_uri()?><br>
    <?php echo get_stylesheet_directory()?><br>
    <?php echo bloginfo('stylesheet_directory'); ?><br>
    <?php echo plugin_dir_url();?>
```

To find the plugin or theme directories see [codex](https://codex.wordpress.org/Determining_Plugin_and_Content_Directories), [require vs include](http://stackoverflow.com/questions/2418473/difference-between-require-include-and-include-once). These return the following 

```html
http://example.dev/wp-content/themes/basictheme/css

http://example.dev/wp-content/themes/basictheme

/Users/arielguzman/mampsites/1stBootstrapToWP/wp-content/themes/basictheme

http://example.dev/wp-content/themes/basictheme

http://example.dev/wp-content/plugins/

```

Functions.php
 - [Sitepoint](https://www.sitepoint.com/wordpress-easy-administration-plugin-1/) --List of customizing functions for admin

Customization API
 - [Codex](https://codex.wordpress.org/Theme_Customization_API)