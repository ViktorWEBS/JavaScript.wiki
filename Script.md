# Синтаксис тега <script>
**js-код пишеться між відкриваючим і закриваючим тегом script:**
<pre><script>...</script></pre>

`<html>`  
`<head>`  
` <script>...</script>`  
` <script src="file.js"></script>`  
`</head>`  
`<body>`  
Цей текст не буде показано, доки браузер не виконає file.js.  
` <script>...</script>`   
`</body>`  
`</html></code>`

**Якщо js-коду багато, то його виносять у окремий файл, який підключають в HTML:**
<pre><script src="/path/to/script.js"></script></pre>

## Шлях до файла:
* **/path/to/script.js** – абсолютний шлях до файла, який містить скрипт (з корня сайта).
* **script.js** - шлях відносно поточної сторінки html
* **https://cdnjs.cloudflare.com/ajax/libs/lodash.js/4.3.0/lodash.js** - повний URL до файла

Браузер сам скачає скрипт і виконає його.

# Декілька скриптів
Щоб підключити декілька скриптів, необхідно використовувати декілька тегів:
<pre><script src="/js/script1.js"></script>
<script src="/js/script2.js"></script></pre>