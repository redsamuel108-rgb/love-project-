<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You ❤️</title>

<style>
body {
    margin: 0;
    overflow: hidden;
    font-family: Arial, sans-serif;
    background: radial-gradient(circle, #1a001a, #000);
    color: white;
}

/* Center content */
.container {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
}

/* Neon text */
.title {
    font-size: 3rem;
    color: #ff4d6d;
    text-shadow: 0 0 20px #ff4d6d;
}

/* Typing text */
#message {
    font-size: 1.5rem;
    margin-top: 10px;
}

/* Button */
button {
    margin-top: 20px;
    padding: 12px 25px;
    border: none;
    border-radius: 25px;
    background: #ff4d6d;
    color: white;
    cursor: pointer;
    box-shadow: 0 0 15px #ff4d6d;
}

/* Hearts */
.heart {
    position: absolute;
    color: red;
    font-size: 20px;
    animation: float 5s linear forwards;
}

@keyframes float {
    from {transform: translateY(0);}
    to {transform: translateY(-100vh);}
}

/* Explosion */
.explode {
    position: absolute;
    font-size: 30px;
    animation: boom 1s ease-out forwards;
}

@keyframes boom {
    0% {opacity: 1; transform: scale(1);}
    100% {opacity: 0; transform: scale(3);}
}
</style>
</head>

<body>

<audio id="music" loop>
    <source src="music.mp3" type="audio/mp3">
</audio>

<div class="container">
    <h1 class="title">For You ❤️</h1>
    <p id="message"></p>
    <button onclick="start()">Tap Me 💖</button>
</div>

<script>
const text = "I love you... I miss you... You mean everything to me ❤️";
let i = 0;

function typeText() {
    if (i < text.length) {
        document.getElementById("message").innerHTML += text.charAt(i);
        i++;
        setTimeout(typeText, 50);
    }
}

function createHeart() {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";

    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.top = window.innerHeight + "px";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 5000);
}

function explode(x, y) {
    for (let i = 0; i < 10; i++) {
        const boom = document.createElement("div");
        boom.className = "explode";
        boom.innerHTML = "💖";

        boom.style.left = x + "px";
        boom.style.top = y + "px";

        document.body.appendChild(boom);

        setTimeout(() => boom.remove(), 1000);
    }
}

function start() {
    document.getElementById("music").play();

    typeText();

    setInterval(createHeart, 200);

    document.addEventListener("click", (e) => {
        explode(e.clientX, e.clientY);
    });
}
</script>

</body>
</html>
