Генерация Gzip производится в автоматическом режиме в боевом окружении и находится рядом с файлом результата с точно таким же именем и расширением `.gz`. Для того, что бы сервер по возможности отдавал эти файлы вместо оригинальных - требуется его настроить соответствующим образом:

### Apache
`.htaccess`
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