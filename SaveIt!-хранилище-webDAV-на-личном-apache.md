Тут будет текст о том, как надо плясать с бубном для того, чтобы тестировать работу SaveIt! на своём "ручном" сервере. Это скорее рецепт, чем учебник, и при возникновении вопросов стоит обращаться к соответствующей документации. Большинство команд предполагают выполнение из-под root'а. И помните: только ситхи всё возводят в абсолют.
**WARNING!!!**
Ещё надо уметь вытаскивать pem сертификаты из того, что мы получили и тащить их в место с рабочим кодом. Такой статус-кво продержится ещё какое-то время: главные задачи на сейчас -- это устойчивый транспортный модуль куда-либо и фундаментальные проблемы.

#Нам понадобятся
0. systemd. Ближе к концу понадобиться перезагрузить apache и будет рассказано, как это сделать. Стоит помнить, что в sysvinit это делается немного по-другому.
1. Apache2. Рекомендуется последний доступный в системе (в Debian 8 Jessie это 2.4.10, хотя всё ниже сказанное должно(в значении может) работать и с версиями от 2.2.22).
2. make-ssl-cert. В Debian она находится в пакете ssl-cert.
3. htpasswd. В Debian - apache2-utils
4. webDAV клиент. Понадобиться в самом конце для проверки работоспособности webDAV. Рекомендуется cadaver. Другие предложения можно посмотреть [здесь](https://help.yandex.ru/disk/webdav.xml)
5. SaveIt! из ветки concept. Отсюда понадобится только замена spaceHost на 'localhost', что можно, в личном порядке, сделать по-другому.

#Подготвка
##Создаём места под хранилище
```  
$ mkdir -p /var/www/webdav
$ chown www-data:www-data /var/www/webdav
$ mkdir -p /var/www/data
$ chgrp www-data /var/www/data
```
##Делаем ключи  
`
$ make-ssl-cert /usr/share/ssl-cert/ssleay.cnf /etc/ssl/private/webdav.srt
`
##Пароли  
```
$ htpasswd -c /var/www/data/webdav.psfile user
$ chmod u=rw g=r /var/www/data/webdav.psfile
$ chown root:www-data /var/www/data/webdav.psfile
```
##Подключаем модули  
`
$ a2enmod ssl dav dav_fs auth_basic
`

#Сайт
Есть два подхода
* для любителей магии и непонятных строк кода. Надо сделать файл /etc/apache2/sites-available/webdav.conf следующего содержания:  

```
<VirtualHost *:443>
        ServerName webdav
    
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/webdav
   
        SSLEngine on
        SSLCertificateFile      /etc/ssl/private/webdav.crt
   
        <FilesMatch "\.(cgi|shtml|phtml|php)$">
                    SSLOptions +StdEnvVars
        </FilesMatch>
        <Directory /usr/lib/cgi-bin>
                    SSLOptions +StdEnvVars
        </Directory>
        BrowserMatch "MSIE [2-6]" \
                    nokeepalive ssl-unclean-shutdown \
                    downgrade-1.0 force-response-1.0
        BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        SSLCipherSuite HIGH:!aNULL:!MD5
        DavLockDB "/var/www/data/davlock.db"
        <Directory "/var/www/webdav">
            Options Indexes
            Dav On
   
            AuthType Basic
            AuthName "webdav"
            AuthUserFile "/var/www/data/webdav.psfile"
            Require valid-user
        </Directory>
    </VirtualHost>
```

* для тех, кто хочет понять, что надо курить. Обычно(читай в Debian) в поставку прикладывается конфиг сайта default-ssl.conf. Копируем его в webdav.conf. Меняем и разкомментируем нужные директивы (хотя бы DocumentRoot). Добавляем строчки

```
        SSLCipherSuite HIGH:!aNULL:!MD5
        DavLockDB "/var/www/data/davlock.db"
        <Directory "/var/www/webdav">
                Options Indexes
                Dav On
   
                AuthType Basic
                AuthName "webdav"
                AuthUserFile "/var/www/data/webdav.psfile"
                Require valid-user
        </Directory>
```

Готово. Осталось подключить его и перезагрузить сервер.  
`
$ a2ensite webdav.conf
$ systemctl apache2 restart
`

#Тестируем.
Запускаем cadaver.  
`
$ cadaver https://localhost
`

Если всё правильно, то он сначала поругается, что сертификат не подписан доверенным источником (он у нас самоподписанный), говорим, что мы понимаем это, вводим логин и пароль и радуемся.