Sol:
Execute:
INSERT INTO 'dbNAME'.'core_config_data' ('config_id', 'scope', 'scope_id', 'path', 'value') VALUES (NULL, 'default', '0', 'dev/static/sign', '0')

Cli:
php bin/magento setup:static-content:deploy
php bin/magento cache:flush
php bin/magento cache:clean

Source: [https://www.mestremagento.com.br/forum/index.php?/topic/3-css-e-javascript-n%C3%A3o-carregam-aparece-uma-pasta-version-nas-requisi%C3%A7%C3%B5es/](https://www.mestremagento.com.br/forum/index.php?/topic/3-css-e-javascript-n%C3%A3o-carregam-aparece-uma-pasta-version-nas-requisi%C3%A7%C3%B5es/)

[Original](https://github.com/magento/magento2/issues/6688)