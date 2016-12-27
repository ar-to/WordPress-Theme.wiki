A nav menu can normally be added using markup as below but to use the Wordpress menu functionality to customize what link we use we need to use template tags and functions. Follow the [developer.wordpress](https://developer.wordpress.org/themes/functionality/navigation-menus/), [codex](https://codex.wordpress.org/Navigation_Menus), and the [wp_nav_menu()](https://developer.wordpress.org/reference/functions/wp_nav_menu/) function.

```html
<nav>
<ul>
<li></li>
</ul>
</nav>
```

Begin by adding the following code to the header.php

```php
<?php wp_nav_menu(); ?>
```

It will add a unordered list of the pages in the admin area with bullet form and allined left and vertical. Now we need to add the menu option inside Appearances within the admin. Add

```php
function register_my_menus() {
  register_nav_menus(
    array(
      'header-menu' => __( 'Header Menu' ),
      'footer-menu' => __( 'Footer Menu' )
     )
   );
 }
 add_action( 'init', 'register_my_menus' );
```

Now a new menu can be created but it will not change the menu pages from above. To add a menu to a template and customize it we add an array as the argument to `wp_nav_menu()`.

```php
<?php wp_nav_menu( array( 'theme_location' => 'header-menu' ) ); ?>
```
