The Loop is Wordpress is responsable for adding the posts' content dynamically inside template pages.

Open index.php and begin by creating a new column inside the row

```php
<div class="col-md-12">
      <?php if ( have_posts() ) : while ( have_posts() ) : the_post(); ?>
          <!--Markup... Display post content-->
          <h1 class="text-center">Post</h1>
          <h2><?php the_title(); //shows post title ?></h2>
          <?php the_content(); //add the post content ?>
      <?php endwhile; ?>
      <?php endif; ?>
</div>
```

