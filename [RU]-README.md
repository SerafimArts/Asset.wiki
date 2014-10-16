Asset
=====
[packagist.org](https://packagist.org/packages/serafim/asset)

### Доступные расширения
 - css
 - js
 - scss
 - sass
 - less
 - coffee

### Установка
1) Добавить следующие строчки в ваш `composer.json` файл и обновите зависимости:
```json
{
    "require": {
        "serafim/asset": "dev-master"
    }
}
```

2) Добавить провайдер в `config/app.php`
```
'Serafim\Asset\Laravel\AssetServiceProvider'
```
и алиас
```
'Asset' => 'Serafim\Asset\Laravel\AssetFacade'
```

### Использование
1) Создайте директории для ассетов
```
app/
    assets/
        javascripts/
        stylesheets/
    
```
\*Название и расположение может быть другим, но рекомендуется к использованию именно такая структура

2) Внутри ваших blade шаблонов
```html
<!doctype html>
<html>
<head>
    <title>Example</title>
    {{asset_link('javascripts/file.js')}}
    {{asset_link('stylesheets/some.scss')}}
</head>
<body>
</body>
</html>
```

3) Перезагрузить страницу и увидеть результат. Это всё!


### Синтаксис манифестов
Вы можете собрать несколько файлов в один, используя специальный синтаксис манифестов
```js
// Подключить один файл
// = require filename.js

// И ещё один
// = require path/to/file.coffee

// Подключить все файлы в директории
// = require all/path/*

// Подключить рекурсивно все файлы в директории
// = require all/path/recursive/**

// Подключить все файлы с требуемым расширением
// = require all/files/with/extension/*.js

// Рекурсивно подключить все файлы с требуемым расширением
// = require all/files/with/extension/**.js

// Подключить все any.js файлы из всех вложенных в каталог some директорий (один уровень вложенности), т.е. звёздочка заменяет слово "любой"
// = require some/*/any.js
```


### Интерфейс сериализации

Прочитать манифест и получить в виде ссылки (например: `<script src="path/to/compiled.file.js"></script>`)
```php
Asset::make('path/to/file.any'); 
// или
Asset::make('path/to/file')->getLink([array $htmlAttributes = array()]); // alias: ->__toString();
// или 
asset_link('path/to/file', [array $htmlAttributes = array()])
```

Вставить в виде исходного кода (например: `<style>body{}</style>`)
```php
Asset::make('path/to/file')->getInline([array $htmlAttributes = array()]);
// или 
asset_source('path/to/file', [array $htmlAttributes = array()])
```

Получить исходный код
```php
Asset::make('path/to/file')->getSources();
```







