# love

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Anisha ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    overflow: hidden;
    font-family: 'Segoe UI', sans-serif;
    background: radial-gradient(circle at center, #48132e, #160b20 65%, #080611);
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
}

.scene {
    position: relative;
    z-index: 2;
    width: 100%;
    padding: 20px;
}

h1 {
    font-size: clamp(35px, 8vw, 65px);
    color: #ff8db8;
    text-shadow: 0 0 15px #ff3d91, 0 0 40px #ff006a;
    margin-bottom: 12px;
}

.subtitle {
    color: #ffd5e5;
    font-size: 18px;
    margin-bottom: 35px;
}

.heart-container {
    perspective: 1000px;
    height: 180px;
    display: flex;
    justify-content: center;
    align-items: center;
    margin: 15px auto 25px;
}

.big-heart {
    font-size: 120px;
    filter: drop-shadow(0 0 25px #ff176c);
    animation: rotateHeart 4s ease-in-out infinite,
               beat 1.2s infinite;
    transform-style: preserve-3d;
}

@keyframes rotateHeart {
    0%, 100% { transform: rotateY(-25deg) rotateX(10deg); }
    50% { transform: rotateY(25deg) rotateX(-10deg); }
}

@keyframes beat {
    0%, 100% { scale: 1; }
    50% { scale: 1.16; }
}

button {
    border: 1px solid #ff9fc4;
    border-radius: 50px;
    padding: 15px 32px;
    background: linear-gradient(135deg, #ff3c83, #c2185b);
    color: white;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 0 20px #ff3c83;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.1);
    box-shadow: 0 0 35px #ff3c83;
}

#letter {
    display: none;
    max-width: 430px;
    margin: 25px auto 0;
    padding: 25px;
    background: rgba(255,255,255,0.1);
    border: 1px solid rgba(255,180,210,0.5);
    border-radius: 20px;
    backdrop-filter: blur(15px);
    box-shadow: 0 0 30px rgba(255,50,130,0.3);
    animation: appear 1s ease;
    line-height: 1.8;
}

#letter h2 {
    color: #ff9ec6;
    margin-bottom: 12px;
}

#letter p {
    color: #ffe5ef;
    font-size: 17px;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(30px) scale(.8);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

.floating-heart {
    position: fixed;
    bottom: -50px;
    pointer-events: none;
    animation: floatUp linear forwards;
    z-index: 1;
}

@keyframes floatUp {
    to {
        transform: translateY(-115vh) rotate(360deg);
        opacity: 0;
    }
}

.star {
    position: fixed;
    width: 3px;
    height: 3px;
    border-radius: 50%;
    background: white;
    box-shadow: 0 0 10px white;
    animation: twinkle 2s infinite alternate;
}

@keyframes twinkle {
    from { opacity: .2; transform: scale(.6); }
    to { opacity: 1; transform: scale(1.5); }
}

.footer {
    margin-top: 25px;
    color: #dba8c0;
    font-size: 13px;
}

@media(max-width: 500px) {
    .subtitle { font-size: 15px; }
    .big-heart { font-size: 100px; }
}
</style>
</head>

<body>

<div class="scene">

    <h1>Hey Anisha ❤️</h1>

    <p class="subtitle">
        Someone has a special message for you...
    </p>

    <div class="heart-container">
        <div class="big-heart">💗</div>
    </div>

    <h2 style="color:#ffc3dc; margin-bottom:20px;">
        You are my favourite person ✨
    </h2>

    <button onclick="openLetter()">
        Open Your Surprise 💌
    </button>

    <div id="letter">
        <h2>My Dearest Anisha 💕</h2>

        <p>
            I don't know how to explain how special
            you are to me.
            Every little thing about you makes
            my world brighter.
            <br><br>

            You make my ordinary days feel magical.
            I wish I could give you all the happiness
            in the world.
            <br><br>

            <strong style="color:#ff8db8;font-size:23px;">
                I LOVE YOU so so much babe. ❤️
            </strong>
            <br><br>

            You're my favourite notification,
            my sweetest thought,
            and my favourite person. 🥹
            <br><br>

            Forever yours. ♾️
        </p>
    </div>

    <div class="footer">
        Made with endless love, just for you ❤️
    </div>

</div>

<script>

// Open the love letter
function openLetter() {
    const letter = document.getElementById("letter");
    letter.style.display = "block";

    document.querySelector("button").innerText =
        "I Love You Anisha ❤️";

    createExplosion();
}

// Floating hearts
function createHeart() {
    const heart = document.createElement("div");
    heart.className = "floating-heart";

    const hearts = ["❤️", "💗", "💕", "💖", "💘"];
    heart.innerHTML = hearts[
        Math.floor(Math.random() * hearts.length)
    ];

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (15 + Math.random() * 30) + "px";
    heart.style.animationDuration = (4 + Math.random() * 5) + "s";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 9000);
}

setInterval(createHeart, 350);

// Background stars
for (let i = 0; i < 65; i++) {
    const star = document.createElement("div");
    star.className = "star";

    star.style.left = Math.random() * 100 + "vw";
    star.style.top = Math.random() * 100 + "vh";
    star.style.animationDelay = Math.random() * 3 + "s";

    document.body.appendChild(star);
}

// Heart explosion on surprise click
function createExplosion() {
    for (let i = 0; i < 35; i++) {
        setTimeout(createHeart, i * 45);
    }
}

</script>

</body>
</html>
