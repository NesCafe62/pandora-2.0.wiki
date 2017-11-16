## Plugins introduction

What is plugin? It is pluggable (installable/uninstallable) separate finished part of application functionality. The main goal is to make them reusable across multiple projects as much as possible, and the second goal is to make them flexible that no need to modify their source code (extend and modify extended version of them) for any behavours people may need in future.

## Basic example

1. Create /apps/app/plugins/products folder

2. Create plugin.products.php in it with following code:
```php
<?php namespace apps\app\plugins;

use core\libs\plugin;

class products extends plugin {

    public function test() {
        echo '<h2>Hello world!</h2>';
    }

}
```

3. Include usage of plugin test at the beginning of the file apps\app\layouts\main.php like this
```php
<?php
use apps\app\plugins\products;

/* ... */
```

4. Insert this line somewhere in body in apps\app\layouts\main.php
```php
    <?php products::instance()->test(); ?>
```

5. You should get "Hello world" message on the site page.

## Adding MVC

Note: You can just copy /apps/app/plugins/books (example plugin) and rename all 'books' occurances to the name you want.

1. Create folders in your plugin folder (/apps/app/plugins/products)
```
/controllers
    controller.product.php
/models
    product.php
/views
    /product // by the name of controller
        items.php
        item.php
        form.php // or you can make separate add.php and update.php
plugin.products.php
routes.php
```

Note: All these directories are optional. For example: you can use only controllers and views folders, or only views.

2. routes.php with following:
```php
<?php
return [
    'productController' => [
        'routeItems' => '/products',
        'routeItem' => '/products/$product_id', // uri like '/books/42' will match that route, and $book_id variable with value 42 will be passed as the first argument in routeItem function
        'routeAdd' => '/products/add',
        'routeUpdate' => '/products/$product_id/update',
        'routeDelete' => ['/products', 'post' => ['action' => 'delete']] // this route will be triggered if post variable 'action' will equal 'delete'
    ]
];
```

3. controllers/product.controller.php:
```php
<?php namespace apps\app\plugins\products\controllers

use apps\app\plugins\products\models\product;
use core\libs\controller;
use core\widgets\form;

class productController extends controller {

    public function routeItems() { // '/products' uri
        $products = product::findAll();
        return $this->render('items', ['products' => $products]);
    }

    public function routeItem($product_id) { // '/products/$product_id' uri
        $product = product::findOne(['id' => $product_id]);
        return $this->render('item', ['product' => $product]);
    }

    public function routeAdd() { // '/products/add' uri
        $product = new product();
        if ($product->load() && $product->save()) { // also could be shortcut $product->loadSave()
            $this->redirect('/products/'.$product->id);
        }
        $form = new form($product);
        return $this->render('form', ['form' => $form, 'uriBack' => '/products']);
    }

    public function routeUpdate($product_id) { // '/products/$product_id/update' uri
        $product = product::findOne(['id' => $product_id]);
        if ($product->load() && $product->save()) {
            $this->redirect('/products/'.$product->id);
        }
        $form = new form($product);
        return $this->render('form', ['form' => $form, 'uriBack' => '/products']);
    }

    public function routeDelete() { // '/products' uri with post variable 'action' = 'delete'
        $book_id = request::post('id');
        if ($book_id) {
            $book = book::findOne(['id' => $book_id]);
            if ($book) {
                $book->delete();
            }
        }
        $this->redirect('/books');
    }

}
```

4. models/product.php:
```php
<?php namespace apps\app\plugins\products\models;

use core\libs\model;

class product extends model {

    public static $table = 'product';

    public static function getFields() {
        return [
            'title',
            'description',
            'price',
            'stock_count'
        ];
    }

    public static function rules() {
        return [
            'title' => ['required','trim'],
            'description' => ['required','trim'],
            'price' => ['required','int'],
            'stock_count' => ['int']
        ];
    }

}
```

5. views/product/items.php:
```php
<div class="products">
    <?php foreach($products as $product): ?>
        <div class="product">
            <a href="/products/<?= $product->id ?>/update" class="title"><?= $product->title ?></a>
            <div class="description"><?= $product->description ?></div>
            <div class="price">$ <?= $product->price ?></div>
            <div class="stock-count">Stock count: <?= $product->stock_count ?></div>
            <button class="button button-to-cart">Add to cart</button>
        </div>
    <?php endforeach; ?>
</div>
```

views/product/item.php:
```php
<div class="product-info">
    <button onclick="window.location.href='/products'" class="button button-back">Back</button>
    <div class="description"><?= $product->description ?></div>
    <div class="price">$ <?= $product->price ?></div>
    <div class="stock-count">Stock count: <?= $product->stock_count ?></div>
    <button class="button button-to-cart">Add to cart</button>
</div>
```

views/product/form.php:
```php
<form method="post" action="<?= $app->uri ?>">
<?php
    $form->input('title', ['label' => 'Title']);
    $form->textarea('description', ['label' => 'Description']);
    $form->input('price', ['label' => 'Price']);
    $form->input('stock_count', ['label' => 'Stock count']);

    if ($form->isUpdate) {
        $form->hidden('id');
    }

    $form->buttonSubmit(($form->isUpdate) ? 'Save' : 'Add');
    $form->buttonLink('Cancel', $uriBack);
?>
</form>
```

6. To enable those routes to work we need to add plugin in /apps/app/plugins/plugins.php array
```php
<?php
return [
    'books',
    'products'
];
```