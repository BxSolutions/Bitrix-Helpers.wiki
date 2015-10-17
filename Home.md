Здесь собраны полезные классы для более удобной работы с **Bitrix Framework**.

BxHelpers\Basket - класс для работы с корзиной.

Для использования библиотеки нужно:

Выгрузить библиотеку в папку `/local/php_interface` на сервере.
Добавить автозагрузчик классов в `/local/php_interface/init.php`

`require_once DIR . '/bxhelpers_autoloader.php';`
`spl_autoload_register('BxHelpers\Autoloader::load', true);`

Подключить необходимый класс, например:

`use BxHelpers\Basket;`

`echo Basket::getUserBasketProductsCost();`