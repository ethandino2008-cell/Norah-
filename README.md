# Norah-
valentine.html
<!DOCTYPE html>
<html>
<head>
    <title>Be My Valentine?</title>
    <style>
        body {
            text-align: center;
            font-family: Arial, sans-serif;
            background-color: #ffdde1;
            margin-top: 100px;
        }

        h1 {
            font-size: 40px;
            color: #d6336c;
        }

        button {
            font-size: 20px;
            padding: 10px 25px;
            margin: 20px;
            cursor: pointer;
            border-radius: 10px;
            border: none;
        }

        #yesBtn {
            background-color: #ff4d6d;
            color: white;
        }

        #noBtn {
            background-color: #6c757d;
            color: white;
            position: absolute;
        }

        #hiddenContent {
            display: none;
            margin-top: 30px;
        }

        img {
            width: 250px;
            margin-top: 20px;
            border-radius: 15px;
        }
    </style>
</head>

<body>

    <h1>Norah, will you be my Valentine? 💘</h1>

    <button id="yesBtn" onclick="showLove()">YES 💖</button>
    <button id="noBtn" onmouseover="moveButton()">NO 😜</button>

    <div id="hiddenContent">
        <h2>You just made me the happiest person alive ❤️</h2>
        <p>Norah, you are my favorite person, my peace, and my forever Valentine. 💌</p>
        <img src="https://photos.app.goo.gl/XtLgm9hXywREeyqd8" alt="Our Photo">
    </div>

<script>
    function showLove() {
        document.getElementById("hiddenContent").style.display = "block";
    }

    function moveButton() {
        var button = document.getElementById("noBtn");
        var x = Math.random() * window.innerWidth - 100;
        var y = Math.random() * window.innerHeight - 50;
        button.style.left = x + "px";
        button.style.top = y + "px";
    }
</script>

</body>
</html>
