The feature image or post thumbnail can be added for all post types using the following inside functions.php. See [codex](https://developer.wordpress.org/reference/functions/add_theme_support/),[developer.wordpress](https://developer.wordpress.org/themes/basics/theme-functions/),[wpbeginner](http://www.wpbeginner.com/beginners-guide/how-to-add-featured-image-or-post-thumbnails-in-wordpress/), [image sizes](http://www.wpbeginner.com/wp-tutorials/how-to-create-additional-image-sizes-in-wordpress/), [add_image_size()](https://developer.wordpress.org/reference/functions/add_image_size/) for more information.

```php
add_theme_support( 'post-thumbnails' );
```

This adds a panel inside the post & page screen towards the right. Clicking "set feature image" opens the media uploader. Adding image does not add it to the template until the following code is used. In this case I added it to the index.php loop

```php
  <?php the_post_thumbnail(); ?>
```

```php
  <?php if ( have_posts() ) : while ( have_posts() ) : the_post(); ?>
          <!--Markup... Display post content-->
          <h1 class="text-center">Post</h1>
          <?php the_post_thumbnail(); ?>
          <h2><a href="<?php the_permalink(); //returns url of current post ?>"><?php the_title(); //shows post title ?></a></h2>
          <?php the_content(); //add the post content ?>
      <?php endwhile; ?>
```

The size of the thumbnail can be changed by using the following inside functions.php but it applies to all instances of the feature image

```php
set_post_thumbnail_size( 50, 50);
```


