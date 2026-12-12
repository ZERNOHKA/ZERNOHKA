# Никита Шестернин

Пишу на React и TypeScript, для серверной части использую Node.js и Express. Ищу работу Junior Frontend или Fullstack-разработчиком.

На стажировке в BLACKCLOUD работал над Kanban-доской для Redmine. Делал фильтры, смену статусов и подключал REST API.

## Что посмотреть

**[ZERNIX Dungeon Assistant](https://app.zernix.ru/)**

Сейчас делаю помощника для мастера D&D. Создай сцену без регистрации, обнови страницу и открой ту же сцену из «Истории».

В [открытом репозитории](https://github.com/ZERNOHKA/ZERNIX-Dungeon-Assistant) оставил раннюю версию на React и Electron. В README показал, как по нажатию кнопки генерируется награда и куда она сохраняется.

**[Softline Advisor](https://github.com/ZERNOHKA/softline-advisor)**

На хакатоне сделал приложение для подбора ПО. В демо можно сравнить две редакции программы и скачать черновик КП. Ключ модели для этого не нужен.

Допустим, ты подтвердил выбор, сервер его сохранил, а до браузера ответ не дошёл. Нажимаешь «Повторить запрос». В [тесте на Playwright](https://github.com/ZERNOHKA/softline-advisor/blob/0a9a9b51b9de08b993f2775635c859c357a1bc43/tests/demo/checkout.spec.ts#L58-L92) проверяю, что в истории осталось одно подтверждение и PDF скачался.

**[Legacy PHP CRM Lab](https://github.com/ZERNOHKA/legacy-php-crm-lab)**

На практике поднимал старую CRM в Docker. Из терминала я видел, что PHP подхватил `php.ini`, а через Apache конфиг не загружался. Собрал отдельный стенд и [воспроизвёл этот сбой](https://github.com/ZERNOHKA/legacy-php-crm-lab/blob/e867e40bda392c5144864e2e10f9730827fb2918/scripts/check-missing-ini.py). Проверка в терминале проходит, а `/health` возвращает 503, хотя все пять записей из базы на месте.

Екатеринбург · удалённо  
[Telegram](https://t.me/ZERNOHKA) · [Email](mailto:sesterninn69@gmail.com)

Хекслет Колледж · Информационные системы и программирование · выпуск в 2027 году
