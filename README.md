# tg-newyorktimes
Mini Telegram WebApp + GPT bot for reading and translating articles
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Новости с GPT</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        h1 { color: #2c3e50; }
        button { margin: 5px; padding: 10px 15px; font-size: 16px; cursor: pointer; }
        #article { margin-top: 20px; white-space: pre-wrap; }
    </style>
</head>
<body>
    <h1>Новости с GPT</h1>
    <p>Выберите статью:</p>
    <button onclick="getArticle(1)">Статья 1</button>
    <button onclick="getArticle(2)">Статья 2</button>
    <button onclick="getArticle(3)">Статья 3</button>
    <div id="article"></div>

    <script>
        async function getArticle(id) {
            // Здесь пример статей, позже можно заменить на API GPT
            const articles = {
                1: "Текст первой статьи...",
                2: "Текст второй статьи...",
                3: "Текст третьей статьи..."
            };
            document.getElementById('article').innerText = articles[id];
        }
    </script>
</body>
</html>
