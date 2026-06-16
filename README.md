<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>پڕۆفایلی بەهێز خالد</title>
    
    <!-- ئایکۆنی ئەپ بۆ سەر شاشەی ئایفۆن -->
    <link rel="apple-touch-icon" href="image.png">
    
    <!-- هێنانی ئایکۆنەکانی فۆنت ئەوسەم -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background: linear-gradient(180deg, #0a0b10 0%, #020204 100%);
            color: #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .ios-container {
            text-align: center;
            max-width: 390px;
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }

        .avatar-box {
            position: relative;
            width: 120px;
            height: 120px;
            margin-bottom: 15px;
        }

        .profile-img {
            width: 100%;
            height: 100%;
            border-radius: 26px;
            object-fit: contain;
            background-color: #ffffff;
            padding: 6px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        h1 {
            font-size: 1.5rem;
            font-weight: 600;
            letter-spacing: -0.5px;
            margin-bottom: 8px;
        }

        /* ستایلی نوێی بەشی زانیاری و دیسکریپشن */
        .description-box {
            max-width: 320px;
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.7);
            line-height: 1.6;
            margin-bottom: 5px;
        }

        .college-tag {
            display: inline-block;
            font-size: 0.75rem;
            background: rgba(0, 255, 65, 0.1);
            color: #00ff41;
            padding: 3px 10px;
            border-radius: 20px;
            margin-top: 5px;
            border: 1px solid rgba(0, 255, 65, 0.2);
            font-family: monospace;
        }

        /* بەشی کۆدی ماتریکس */
        .matrix-divider {
            width: 100%;
            height: 45px;
            margin: 20px 0;
            font-family: 'Courier New', Courier, monospace;
            font-size: 11px;
            color: #00ff41;
            overflow: hidden;
            line-height: 15px;
            letter-spacing: 4px;
            opacity: 0.6;
            pointer-events: none;
            direction: ltr;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        /* بەشی ئایکۆنە ئاسۆییەکان (دۆکی ئایفۆن) */
        .horizontal-dock {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 18px;
            background: rgba(255, 255, 255, 0.04);
            padding: 14px 22px;
            border-radius: 24px;
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.06);
            box-shadow: 0 10px 35px rgba(0, 0, 0, 0.3);
        }

        .icon-btn {
            display: flex;
            justify-content: center;
            align-items: center;
            width: 48px;
            height: 48px;
            text-decoration: none;
            background: rgba(255, 255, 255, 0.03);
            border-radius: 13px;
            transition: all 0.2s cubic-bezier(0.25, 1, 0.5, 1);
            border: 1px solid rgba(255, 255, 255, 0.03);
        }

        .icon-btn i {
            font-size: 1.4rem;
        }

        .icon-btn:active, .icon-btn:hover {
            transform: scale(0.9);
            background: rgba(0, 255, 65, 0.1);
            border-color: rgba(0, 255, 65, 0.3);
            box-shadow: 0 0 10px rgba(0, 255, 65, 0.2);
        }

        /* ڕەنگی ئایکۆنەکان */
        .fa-facebook { color: #1877f2; }
        .fa-instagram { color: #e1306c; }
        .fa-tiktok { color: #ffffff; }
        .fa-snapchat { color: #fffc00; }
        .fa-whatsapp { color: #25d366; }
    </style>
</head>
<body>

    <div class="ios-container">
        <div class="avatar-box">
            <img src="image.png" alt="لۆگۆ" class="profile-img">
        </div>
        
        <!-- ناوی خۆت لێرە جێگیرکراوە -->
        <h1>بەهێز خالد عودل</h1>
        
        <!-- بەشی دیسکریپشن و زانیارییەکانت -->
        <div class="description-box">
            <p>خوێندکاری زانکۆی کەرکوک لە کۆلێژی زانستی کۆمپیوتەر و زانیاری و تەکنەلۆژیا</p>
            <span class="college-tag">CSIT // قۆناغی چوارەم</span>
        </div>

        <!-- بەشی کۆدی ماتریکس -->
        <div class="matrix-divider" id="matrixContainer"></div>

        <!-- بەشی ئایکۆنە ئاسۆییەکان -->
        <div class="horizontal-dock">
            <a href="#" target="_blank" class="icon-btn" title="فەیسبووک">
                <i class="fab fa-facebook"></i>
            </a>

            <a href="#" target="_blank" class="icon-btn" title="ئینستاگرام">
                <i class="fab fa-instagram"></i>
            </a>

            <a href="#" target="_blank" class="icon-btn" title="تیک تۆک">
                <i class="fab fa-tiktok"></i>
            </a>

            <a href="#" target="_blank" class="icon-btn" title="سناپچات">
                <i class="fab fa-snapchat"></i>
            </a>

            <a href="#" target="_blank" class="icon-btn" title="واتسئەپ">
                <i class="fab fa-whatsapp"></i>
            </a>
        </div>
    </div>

    <script>
        const container = document.getElementById('matrixContainer');
        const rows = 2; // کەمکرایەوە بۆ ٢ دێڕ بۆ ڕێکی زیاتر لە مۆبایل
        
        function generateMatrix() {
            let matrixText = "";
            for (let i = 0; i < rows; i++) {
                let line = "";
                for (let j = 0; j < 22; j++) {
                    line += Math.round(Math.random());
                }
                matrixText += line + "<br>";
            }
            container.innerHTML = matrixText;
        }

        setInterval(generateMatrix, 120);
    </script>

</body>
</html>
