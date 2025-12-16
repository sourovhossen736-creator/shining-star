# shining-star
shining-star bot for eran
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SHINING STAR</title>

    <!-- Monetag SDK -->
    <script src="//libtl.com/sdk.js"
        data-zone="10333572"
        data-sdk="show_10333572"></script>

    <style>
        :root {
            --primary: #FFA500;
            --secondary: #FF8C00;
            --dark: #121212;
            --light: #f5f5f5;
            --card-bg: #1f1f1f;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #ff9800, #1a1a2e);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
        }

        .container {
            width: 100%;
            max-width: 420px;
            background: var(--card-bg);
            border-radius: 18px;
            overflow: hidden;
            box-shadow: 0 10px 25px rgba(0,0,0,.5);
        }

        .header {
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            padding: 20px;
            text-align: center;
            font-weight: bold;
            font-size: 22px;
        }

        .content {
            padding: 20px;
            text-align: center;
        }

        .stats {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
        }

        .stat {
            width: 48%;
            background: rgba(255,255,255,0.05);
            padding: 15px;
            border-radius: 12px;
        }

        .stat h3 {
            font-size: 13px;
            color: #aaa;
        }

        .stat span {
            font-size: 22px;
            font-weight: bold;
            color: #ffa500;
        }

        .btn {
            margin-top: 15px;
            padding: 15px;
            width: 100%;
            border: none;
            border-radius: 14px;
            font-size: 16px;
            font-weight: bold;
            background: linear-gradient(45deg, #ffa500, #ff6f00);
            color: white;
            cursor: pointer;
        }

        .note {
            margin-top: 12px;
            font-size: 12px;
            color: #aaa;
        }
    </style>
</head>

<body>
<div class="container">
    <div class="header">SHINING STAR ⭐</div>

    <div class="content">
        <div class="stats">
            <div class="stat">
                <h3>Watched Ads</h3>
                <span id="ads">0</span>
            </div>
            <div class="stat">
                <h3>Points</h3>
                <span id="points">0.00</span>
            </div>
        </div>

        <button class="btn" onclick="watchAd()">🎥 Watch Ad & Earn</button>
        <div class="note">Manual ads only • Monetag Safe</div>
    </div>
</div>

<script>
    let ads = localStorage.getItem("ads") ? parseInt(localStorage.getItem("ads")) : 0;
    let points = localStorage.getItem("points") ? parseFloat(localStorage.getItem("points")) : 0;

    document.getElementById("ads").innerText = ads;
    document.getElementById("points").innerText = points.toFixed(2);

    function watchAd() {
        if (typeof show_10333572 === "function") {
            show_10333572().then(() => {
                ads++;
                points += 0.5;

                localStorage.setItem("ads", ads);
                localStorage.setItem("points", points);

                document.getElementById("ads").innerText = ads;
                document.getElementById("points").innerText = points.toFixed(2);
            });
        } else {
            alert("Ad not loaded, try again");
        }
    }
</script>
</body>
</html>
