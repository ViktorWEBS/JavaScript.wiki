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

**Якщо js-кода багато, то його виносять у окремий файл, який підключають в HTML:**
<pre><script src="/path/to/script.js"></script></pre>