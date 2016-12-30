Если вы не хотите зависеть от изменений движка или хотите внести собственные правки в его код, то необходимо:
* Скачать zip файл репозитория
* Перенести .js файлы из папки src на ваш сервер
* Переделать абсолютные зависимости в index.html и mobile.html в локальные.
`<script type="text/javascript" src="https://sneakbug8.github.io/VLR/src/cookie.js"></script>
<script type="text/javascript" src="https://sneakbug8.github.io/VLR/src/typed.js"></script>
<script type="text/javascript" src="https://sneakbug8.github.io/VLR/src/app.js"></script>`

В

`<script type="text/javascript" src="cookie.js"></script>
<script type="text/javascript" src="typed.js"></script>
<script type="text/javascript" src="app.js"></script>`