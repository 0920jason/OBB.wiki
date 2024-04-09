<!DOCTYPE html>
<html lang="en">
<head>
    <!-- ... 其他標籤 ... -->
    <style>
        /* ... 其他樣式 ... */

        /* 摘要樣式 */
        .summary {
            color: #666;
            font-style: italic;
            margin-bottom: 10px;
        }

        /* 標籤樣式 */
        .tags {
            margin-top: 10px;
        }

        .tag {
            display: inline-block;
            background-color: #efefef;
            border-radius: 3px;
            padding: 5px;
            margin-right: 5px;
            font-size: 0.8em;
        }

        /* 聯繫表單樣式 */
        .contact-form {
            background-color: #fff;
            padding: 20px;
            margin-top: 30px;
            box-shadow: 0 5px 15px rgba(0,0,0,.1);
        }

        .contact-form h2 {
            margin-bottom: 15px;
        }

        .contact-form input,
        .contact-form textarea {
            width: 100%;
            padding: 10px;
            margin-bottom: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }

        .contact-form button {
            background-color: #333;
            color: #fff;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .contact-form button:hover {
            background-color: #555;
        }
    </style>
</head>
<body>
    <!-- ... 其他內容 ... -->

    <!-- 聯繫表單 -->
    <div class="content contact-form" id="contact">
        <h2>聯繫我們</h2>
        <input type="text" placeholder="您的名字">
        <input type="email" placeholder="您的郵箱">
        <textarea placeholder="您的訊息"></textarea>
        <button type="submit">發送</button>
    </div>

    <script>
        // ... 其他腳本 ...

        // 隨機背景顏色
        function randomBgColor() {
            var hex = Math.floor(Math.random() * 0xFFFFFF);
            return "#" + ("000000" + hex.toString(16)).substr(-6);
        }

        // 應用隨機背景顏色
        document.body.style.backgroundColor = randomBgColor();

        // 滾動時淡入內容
        window.addEventListener('scroll', function() {
            var contentElements = document.querySelectorAll('.content');
            var windowHeight = window.innerHeight;
            contentElements.forEach(function(content) {
                var elementTop = content.getBoundingClientRect().top;
                if (elementTop < windowHeight - 100) {
                    content.style.opacity = 1;
                    content.style.transform = 'translateY(0)';
                }
            });
        });
    </script>
</body>
</html># 
