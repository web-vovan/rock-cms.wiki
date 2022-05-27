## Смена логотипа

Изменить логотип можно в **config/adminlte.php**

```
'logo' => '<b>Admin</b>LTE',
'logo_img' => 'vendor/adminlte/dist/img/AdminLTELogo.png',
'logo_img_class' => 'brand-image img-circle elevation-3',
'logo_img_xl' => null,
'logo_img_xl_class' => 'brand-image-xs',
'logo_img_al
```

## Настройка меню

По умолчанию все пункты меню прописываются в **config/adminlte.php**. 

```
'menu' => [
    // Navbar items:
    [
        'type'         => 'navbar-search',
        'text'         => 'search',
        'topnav_right' => true,
    ],
...
```

Для удобства настройку массива с меню можно вынести в отдельный класс