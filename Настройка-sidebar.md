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

```
<?php

namespace App\Helpers;

class MenuHelper
{
    public static function getMenu(): array
    {
        return [
            ['header' => 'РАЗДЕЛЫ САЙТА'],
            [
                'text' => 'Новости',
                'icon' => 'far fa-fw fa-file',
                'submenu' => [
                    [
                        'icon' => '',
                        'shift' => 'ml-4',
                        'text' => 'Список новостей',
                        'route' => 'news.list',
                    ],
                ],
            ],
        ];
    }
}
```

Созданный класс вызываем в **config/adminlte.php**

```'menu' => \App\Helpers\MenuHelper::getMenu(),```

Подробнее почитать про настройку меню можно в доках adminlte 

https://github.com/jeroennoten/Laravel-AdminLTE/wiki/Menu-Configuration

https://github.com/jeroennoten/Laravel-AdminLTE/wiki/Special-Menu-Items