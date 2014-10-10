Asset
=====
#### Asset Compiler для Laravel 4
[Composer package](https://packagist.org/packages/serafim/asset)


### Установка
1) Добавить имя пакета в ваш `composer.json` файл и обновить зависимости composer'а (composer update)
```json
{
    "require": {
        "serafim/asset": "dev-master"
    }
}
```

2) Добавить провайдер в `config/app.php`
```
'Asset\Provider\AssetServiceProvider'
```


### Использование
1) Создать каталоги с ассетами, например:
```
app/
    assets/
        javascripts/
        stylesheets/
    
```
\*Имена каталогов и их расположение могут быть любыми, но данный подход рекомендованный к использованию.

2) Внутри вашего blade шаблона:
```html
<!doctype html>
<html>
<head>
    <title>Example</title>
    {{app('asset')->make('javascripts/file.js')}}
    {{app('asset')->make('stylesheets/some.scss')}}
</head>
<body>
</body>
</html>
```

3) Перезагрузите страницу и наблюдайте результат


### Синтаксис манифестов
Вы можете собирать несколько файлов в один, используя специальный синтаксис внутри ваших файлов
```js
// = require filename.js
// = require path/to/file.coffee 

Функционал, который пока не реализован:
// = require all/path/*
// = require all/path/recursive/**
// = require all/files/with/extension/*.js
```


### Методы отображения:

Проверять включения синтаксиса манифеста внутри всех включённых файлов, рекурсивно
```php
->make('path/to/file' [, bool $includeRecursive = false]);
```

Отобразить внутри "инлайнового" тега (например: `<style>body{}</style>`)
```php
->make('path/to/file')->getInline([array $htmlAttributes = array()]);
```

Вернуть полный путь к скомпилированному файлу (например: `/var/www/public/asset/hash.js`)
```php
->make('path/to/file')->getSourcesPath();
```

Вернуть только сами исходники (без тегов)
```php
->make('path/to/file')->getSources();
```

Вернуть в виде ссылки на файл (например: `<script src="path/to/[md5_hash]_compiled.file.js"></script>`)
```php
->make('path/to/file')->getLink([array $htmlAttributes = array()]);

// alias: ->__toString(); - т.е. вызывается по умолчанию
```









