# Cupcakee-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Chocolate Day Saeee</title>

<style>
    body {
        margin: 0;
        padding: 0;
        font-family: 'Segoe UI', sans-serif;
        background: linear-gradient(135deg, #3e1f0d, #6b3a1e);
        color: #fff;
        text-align: center;
        overflow: hidden;
    }

    h1 {
        margin-top: 40px;
        font-size: 2.5rem;
    }

    h2 {
        font-weight: normal;
        margin-top: 10px;
        color: #ffd6a5;
    }

    .card {
        background: rgba(0,0,0,0.4);
        margin: 40px auto;
        padding: 25px;
        width: 90%;
        max-width: 400px;
        border-radius: 20px;
        box-shadow: 0 0 20px rgba(0,0,0,0.6);
    }

    .card p {
        font-size: 1.1rem;
        line-height: 1.6;
    }

    button {
        margin-top: 20px;
        padding: 12px 25px;
        font-size: 1rem;
        border: none;
        border-radius: 25px;
        background: #ff7a00;
        color: #fff;
        cursor: pointer;
        transition: 0.3s;
    }

    button:hover {
        background: #ff9f1c;
        transform: scale(1.05);
    }

    .choco {
        position: fixed;
        top: -50px;
        font-size: 30px;
        animation: fall linear infinite;
    }

    @keyframes fall {
        0% { transform: translateY(0); opacity: 1; }
        100% { transform: translateY(110vh); opacity: 0; }
    }
</style>
</head>

<body>

<h1>🍫 Happy Chocolate Day 🍫</h1>
<h2>For My Sweet Saeee 💖</h2>

<div class="card">
    <p>
        Chocolate is sweet,<br>
        But not sweeter than you.<br><br>
        Every bite reminds me of your smile,<br>
        Every moment reminds me of us 💕<br><br>
        Today, I gift you chocolates,<br>
        But my heart is already yours, Saeee 🍫💖
    </p>

    <button onclick="showLove()">Tap for a Surprise 💝</button>
</div>

<script>
function showLove() {
    alert("Saeee 💖 You are my favorite sweetness. Happy Chocolate Day 🍫");
}

// Falling chocolates
setInterval(() => {
    const choco = document.createElement("div");
    choco.classList.add("choco");
    choco.innerHTML = "🍫";
    choco.style.left = Math.random() * 100 + "vw";
    choco.style.animationDuration = (3 + Math.random() * 3) + "s";
    document.body.appendChild(choco);

    setTimeout(() => {
        choco.remove();
    }, 6000);
}, 300);
</script>

</body>
</html>
