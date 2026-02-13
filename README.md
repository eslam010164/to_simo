<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>إلى شيمو ❤️</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@400;700&display=swap');

        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #ffafbd, #ffc3a0);
            font-family: 'Cairo', sans-serif;
            overflow: hidden;
        }

        .card {
            background: rgba(255, 255, 255, 0.9);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
            max-width: 500px;
            width: 90%;
            border: 2px solid #ff4d6d;
            position: relative;
            z-index: 1;
            animation: fadeIn 2s ease-in;
        }

        h1 {
            color: #ff4d6d;
            font-family: 'Amiri', serif;
            margin-bottom: 20px;
        }

        p {
            color: #594d5b;
            line-height: 1.8;
            font-size: 1.2rem;
            margin-bottom: 20px;
        }

        .highlight {
            color: #c9184a;
            font-weight: bold;
            font-size: 1.4rem;
        }

        .heart {
            color: #ff4d6d;
            font-size: 50px;
            animation: beat 1s infinite alternate;
            margin-bottom: 10px;
        }

        /* أنيميشن القلوب المتساقطة */
        .floating-heart {
            position: absolute;
            color: rgba(255, 77, 109, 0.3);
            font-size: 20px;
            user-select: none;
            pointer-events: none;
            animation: float 5s linear infinite;
        }

        @keyframes beat {
            to { transform: scale(1.2); }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes float {
            0% { transform: translateY(100vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
        }
    </style>
</head>
<body>

    <div class="card">
        <div class="heart">❤️</div>
        <h1>إلى شيمو..</h1>
        <p>
            ممكن ده أول عيد حب لينا، وانتي متغيرة أه بس <span class="highlight">بحبك ومتعلق بيكي</span>.
        </p>
        <p>
            بحبك أوي وكل سنة وإحنا مع بعض، وكل عيد حب وإحنا مع بعض.. حصل كذا حاجة أه بس بحبك أوي أوي يا <span class="highlight">شيمو</span>.
        </p>
        <p>
            أتمنى في يوم نرجع زي الأول، وأنا هحاول بكل طاقتي بكدة.
        </p>
        <p class="highlight">كل سنة وإحنا مع بعض يا روحي ♥</p>
    </div>

    <script>
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('floating-heart');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = Math.random() * 3 + 2 + 's';
            document.body.appendChild(heart);
            setTimeout(() => { heart.remove(); }, 5000);
        }
        setInterval(createHeart, 300);
    </script>

</body>
</html>
