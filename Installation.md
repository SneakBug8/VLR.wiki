Для установки и использования продукта вам необходим аккаунт на GitHub, созданный аккаунт и немного времени.
Основы Git вы можете изучить [тут](try.github.io).

* Скачайте zip файл репозитория

![](http://image.prntscr.com/image/0aa2e208f97e4da38ed3ec31cce7d4c7.png)

* Перенесите содержимое одного из `examples` в корень репозитория.

![](http://image.prntscr.com/image/86d774c1b3134184b9aad499b6a4b8ff.png)

* Включите GitHub Pages в настройках репозитория

![](http://image.prntscr.com/image/198f8b7d66fc4cb484bf5f0d4e712417.png)

* Создавайте!

## Advanced установка (для Advanced пользователей)
В файл, где хотите использовать движок, добавьте следующий код:

`<script src="https://code.jquery.com/jquery-3.1.1.min.js"   integrity="sha256-hVVnYaiADRTO2PzUGmuLJr8BLUSjGIZsDYGmIJLv2b8="   crossorigin="anonymous"></script><script type="text/javascript" src="settings.js"></script><script type="text/javascript" src="https://sneakbug8.github.io/VLR/src/cookie.js"></script><script type="text/javascript" src="https://sneakbug8.github.io/VLR/src/typed.js"></script><script type="text/javascript" src="https://sneakbug8.github.io/VLR/plugins/music.js"></script><script type="text/javascript" src="https://sneakbug8.github.io/VLR/src/app.js"></script><script type="text/javascript" src="game.js"></script>`

Скопируйте себе на сайт файлы `settings.js` и `game.js`.

В код страницы, в место, где хотите увидеть приложение, вставьте следующий html код:

`<div class="game"><table class="trat"><tr><td><div class="image"></div></td><td><div class="text"><p class="desc" id="desc"></p></div></td></tr></table><div class="actions"><ul class="do" id="do"><li></li></ul></div></div>`
## Подключение плагинов
Для подключения плагинов добавьте в `head` файла`index.html` следующий код:

`<script type="text/javascript" src="https://sneakbug8.github.io/VLR/plugins/plugin.js"></script> `

Заменив plugin на название плагина.