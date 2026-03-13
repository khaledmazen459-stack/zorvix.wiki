Welcome to the zorvix wiki!<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZORVIX | معرض المواقع</title>
    <style>
        /* الخطوط والألوان */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #121212;
            color: #f0f0f0;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #1f1f1f;
            padding: 20px;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: 2em;
            color: #00d1b2;
        }

        nav {
            margin-top: 10px;
        }

        nav a {
            color: #f0f0f0;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #00d1b2;
        }

        main {
            padding: 40px 20px;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
        }

        .site-card {
            background-color: #1f1f1f;
            border-radius: 12px;
            padding: 20px;
            transition: transform 0.3s, box-shadow 0.3s;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .site-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 209, 178, 0.3);
        }

        .site-card img {
            width: 100%;
            border-radius: 10px;
            margin-bottom: 15px;
        }

        .site-card h3 {
            margin: 0 0 10px 0;
            color: #00d1b2;
        }

        .site-card p {
            font-size: 0.9em;
            color: #ccc;
            flex-grow: 1;
        }

        .site-card a {
            margin-top: 10px;
            padding: 10px 15px;
            background-color: #00d1b2;
            color: #121212;
            text-decoration: none;
            border-radius: 8px;
            text-align: center;
            font-weight: bold;
            transition: background 0.3s;
        }

        .site-card a:hover {
            background-color: #00a387;
        }

        footer {
            text-align: center;
            padding: 20px;
            background-color: #1f1f1f;
            margin-top: 40px;
            color: #777;
        }

        /* زرار التبديل بين الظلام والنهار */
        #toggleTheme {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #00d1b2;
            border: none;
            padding: 10px 15px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            color: #121212;
            transition: background 0.3s;
        }

        #toggleTheme:hover {
            background-color: #00a387;
        }
    </style>
</head>
<body>
    <header>
        <h1>ZORVIX</h1>
        <nav>
            <a href="#">الرئيسية</a>
            <a href="#">المواقع</a>
            <a href="#">اتصل بنا</a>
        </nav>
    </header>

    <main id="sitesContainer">
        <!-- سيتم إضافة المواقع بواسطة JavaScript -->
    </main>

    <footer>
        جميع الحقوق محفوظة © 2026 ZORVIX
    </footer>

    <button id="toggleTheme">تبديل الوضع</button>

    <script>
        // مصفوفة المواقع: يمكن إضافة المزيد بسهولة
        const sites = [
            {
                title: "موقع تجريبي 1",
                description: "هذا الموقع يستخدم لعرض تجربة تصميم موقع حديث.",
                image: "https://via.placeholder.com/400x200?text=ZORVIX+1",
                link: "#"
            },
            {
                title: "موقع تجريبي 2",
                description: "تصميم عصري ومتجاوب مع جميع الأجهزة.",
                image: "https://via.placeholder.com/400x200?text=ZORVIX+2",
                link: "#"
            },
            {
                title: "موقع تجريبي 3",
                description: "معرض مواقع احترافي وجذاب.",
                image: "https://via.placeholder.com/400x200?text=ZORVIX+3",
                link: "#"
            }
        ];

        const container = document.getElementById('sitesContainer');

        // إنشاء الكروت تلقائيًا
        sites.forEach(site => {
            const card = document.createElement('div');
            card.classList.add('site-card');
            card.innerHTML = `
                <img src="${site.image}" alt="${site.title}">
                <h3>${site.title}</h3>
                <p>${site.description}</p>
                <a href="${site.link}" target="_blank">زيارة الموقع</a>
            `;
            container.appendChild(card);
        });

        // تبديل الوضع الليلي/النهاري
        const toggleTheme = document.getElementById('toggleTheme');
        toggleTheme.addEventListener('click', () => {
            document.body.classList.toggle('light-mode');
            if(document.body.classList.contains('light-mode')){
                document.body.style.backgroundColor = "#f5f5f5";
                document.body.style.color = "#121212";
            } else {
                document.body.style.backgroundColor = "#121212";
                document.body.style.color = "#f0f0f0";
            }
        });
    </script>
</body>
</html>
