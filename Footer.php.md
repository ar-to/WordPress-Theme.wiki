Create a `<footer>` tag before the Jquery script. Then add the following template tags or functions:

- bloginfo()
- [echo date()](http://www.w3schools.com/php/func_date_date.asp)

```php
<footer>
  <div class="container">
    <div class="row">
      <div class="col-md-12">
        <p><?php bloginfo(); //default is 'name' ?> &copy; Copyright <?php echo date("F Y") //displays date dynamically?></p>
      </div>
    </div>
  </div>
</footer>
```