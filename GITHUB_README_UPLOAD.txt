ГОТОВО ДЛЯ GITHUB PAGES

Загружайте на GitHub НЕ эту папку целиком, а файлы и папки внутри нее:

index.html
README.txt
GITHUB_README_UPLOAD.txt
.nojekyll
api
assets
catalog
pages
services

Правильные пути:
- для главной: assets/css/style.css и assets/js/main.js
- для страниц в папках: ../assets/css/style.css и ../assets/js/main.js

После загрузки включите Pages:
Settings -> Pages -> Deploy from a branch -> main -> / root -> Save

ВАЖНО:
GitHub Pages не запускает PHP, поэтому api/send.php на GitHub не отправит заявку в Telegram.
Для реальной Telegram-формы нужно заливать этот же сайт на PHP-хостинг и заполнить api/config.php.
