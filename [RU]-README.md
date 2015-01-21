Asset
=====
[packagist.org](https://packagist.org/packages/serafim/asset)

### Доступные расширения
 - css
 - js
 - scss (нативный php драйвер)
 - sass (нативный php драйвер)
 - less (нативный php драйвер)
 - coffee (нативный php драйвер)

### Доступные фреймворки
 - Scss Compass (http://compass-style.org) -"serafim/scssphp-compass"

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
'Serafim\Asset\AssetServiceProvider'
```
и алиас (опционально)
```
'Asset' => 'Serafim\Asset\Facade'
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


### Конфигурация
`php artisan config:publish serafim/asset`

Файл конфигурации выглядит следующим образом:

```php
return [
    // Включение или отключение перманентного кеширования файлов
    'cache'     => (bool)App::environment('production'),

    // Уровень сжатия публичных файлов (-1 отменяет публикацию gzip)
    'gzip'      => (bool)App::environment('production')?5:-1;

    // Способ генерации путей (advanced - 26/0d/4fd6262eb7741ac1-manifest.js, default - 260d4fd6262eb7741ac1-manifest.js)
    'publish'   => 'advanced',

    // Каталоги, где производить поиск файлов (при вызове метода make или вызове функций asset_link\asset_source)
    'paths'     => [
        app_path('assets'),
        app_path('assets/javascripts'),
        app_path('assets/stylesheets'),
        base_path('lib/assets'),
        base_path('lib/assets/javascripts'),
        base_path('lib/assets/stylesheets'),
    ],

    // публичная директория
    'public' => public_path('assets'),

    // URL адрес 
    'url' => URL::to('/assets'),

    // драйвера для файлов (название_класса => [расширение])
    'drivers' => [
        'Serafim\\Asset\\Driver\\CoffeePhpDriver'   => ['coffee'],
        'Serafim\\Asset\\Driver\\JsDriver'          => ['js'],

        'Serafim\\Asset\\Driver\\ScssPhpDriver'     => ['scss'],
        'Serafim\\Asset\\Driver\\SassPhpDriver'     => ['sass'],
        'Serafim\\Asset\\Driver\\LessPhpDriver'     => ['less'],
        'Serafim\\Asset\\Driver\\CssPhpDriver'      => ['css'],
    ],

    // сериализаторы для исходящих файлов (расширение => название_класса)
    'output' => [
        'js'    => 'Serafim\\Asset\\Serialize\\JsSerialize',
        'css'   => 'Serafim\\Asset\\Serialize\\CssSerialize',
    ],

    // минификаторы (пока не реализовано)
    'minify' => [
        'enable'      => (bool)App::environment('production'),
        'javascripts' => 'Serafim\\Asset\\Minify\\JsNativeMinify',
        'stylesheets' => 'Serafim\\Asset\\Minify\\CssNativeMinify',
    ],
];
```

### Синтаксис манифестов
Вы можете собрать несколько файлов в один, используя специальный синтаксис манифестов.
```js
// Подключить один файл
// = require filename.js

// И ещё один
// = require path/to/file.coffee

// Подключить все файлы в директории
// = require all/path/*
/**
 * По умолчанию производится поиск по всем вложенным директориям, причём
 * вложенные директории подключаются первыми. Для того, чтобы настроить 
 * уровень вложенности, порядок подключения и имена - используйте модификаторы (см. ниже)
 */

// Подключить все файлы с требуемым расширением
// = require all/files/with/extension/*.js
/**
 * Аналог "all/files/with/extension/*" и модификатора name:*.js
 */

// Использование модификаторов
// = require(sort:name, depth:==0) some/*
/**
 * Существующие модификаторы:
 *
 * sort - сортировка
 *   name - по имени
 *   type - по типу
 *   time - по времени модификации файла
 *
 * rsort - обратная сортировка
 *   name - по имени
 *   type - по типу
 *   time - по времени модификации файла
 *
 * name - указать имя файлов
 *   *.js - все файлы с расширением js (* - любой символ)
 *   /\.js$/ - или с помощью регулярного выражения
 *   Ta* - все файлы, начинающиеся на Ta****
 * 
 * not - имя файлов, исключающиеся из выборки
 *   *.js - все файлы с расширением js (* - любой символ)
 *   /\.js$/ - или с помощью регулярного выражения
 *   Ta* - все файлы, начинающиеся на Ta****
 * 
 * size - указать размер файлов
 *   [оператор сравнения] [размер] [тип], например "< 100K" (без кавычек)
 *   >, >=, <, <=, ==, != - доступные операторы сравнения
 *   k, ki, m, mi, g, gi - типы (килобайты, мегабайты, гигабайты соответственно). Постфикс `i` означает 2**n версию см.[IEC стандарт] http://physics.nist.gov/cuu/Units/binary.html
 * 
 * depth - указать глубину вложенности
 *   [оператор сравнения] [уровень вложенности], например "==0" (без кавычек) обозначает "без вложенности"
 *   >, >=, <, <=, ==, != - доступные операторы сравнения
 *   
 * exclude - добавить указанные директории в исключения
 *   temp - исключить директорию temp из выборки
 */
```


### Интерфейс сериализации

Прочитать манифест и получить в виде ссылки (например: `<script src="path/to/compiled.file.js"></script>`)
```php
Asset::make('path/to/file.ext'); 
// или
Asset::make('path/to/file.ext')->toLink([array $htmlAttributes = array()]); // alias: ->__toString();
// или 
asset_link('path/to/file.ext', [array $htmlAttributes = array()])
```

Вставить в виде исходного кода (например: `<style>body{}</style>`)
```php
Asset::make('path/to/file.ext')->toInline([array $htmlAttributes = array()]);
// или 
asset_source('path/to/file.ext', [array $htmlAttributes = array()])
```

Получить исходный код
```php
Asset::make('path/to/file.ext')->getSources();
```

### Публикация Gzip

По умолчанию сервера умеют передавать файлы с gzip сжатием, обычно это делается налету, но можно настроить сервер так, что бы вместо траты ресурсов на сжатие исходных файлов он читал уже существующие из файловой системы.

##### Apache
`.htaccess` (Laravel 4.2)
```htaccess
<IfModule mod_rewrite.c>
    <IfModule mod_negotiation.c>
        Options -MultiViews
    </IfModule>

    RewriteEngine On

    # Redirect Trailing Slashes...
    RewriteRule ^(.*)/$ /$1 [L,R=301]

    RewriteCond %{HTTP:Accept-encoding} gzip
    RewriteCond %{REQUEST_FILENAME}\.gz -s
    RewriteRule ^(.*)\.(css|js|ttf|woff) $1\.$2\.gz [QSA]
    RewriteRule \.css\.gz$ - [T=text/css,E=no-gzip:1,E=FORCE_GZIP]
    RewriteRule \.js\.gz$ - [T=text/javascript,E=no-gzip:1,E=FORCE_GZIP]
    RewriteRule \.woff\.gz$ - [T=application/font-woff,E=no-gzip:1,E=FORCE_GZIP]
    RewriteRule \.ttf\.gz$ - [T=application/x-font-ttf,E=no-gzip:1,E=FORCE_GZIP]
    Header set Content-Encoding gzip env=FORCE_GZIP

    # Handle Front Controller...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]
</IfModule>
```