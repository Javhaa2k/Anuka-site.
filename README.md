<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Love ❤️</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: radial-gradient(circle at center, #1a0000, #000000);
    color: white;
    overflow: hidden;
}

.container {
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    text-align: center;
    padding: 20px;
}

h1 {
    font-size: 2.8rem;
    margin-bottom: 30px;
    animation: fadeIn 2s ease;
}

.buttons button {
    display: block;
    margin: 10px auto;
    padding: 14px 28px;
    border: none;
    border-radius: 12px;
    background: linear-gradient(45deg, #ff0040, #ff3366);
    color: white;
    font-size: 18px;
    cursor: pointer;
    transition: 0.3s;
}

.buttons button:hover {
    transform: scale(1.15);
}

#page2 {
    display: none;
    position: relative;
}

.message {
    font-size: 1.9rem;
    line-height: 1.6;
    animation: fadeIn 2s ease;
}

canvas {
    position: absolute;
    top: 0;
    left: 0;
}

@keyframes fadeIn {
    from {opacity: 0; transform: translateY(20px);} 
    to {opacity: 1; transform: translateY(0);} 
}
</style>
</head>

<body>

<div class="container" id="page1">
    <h1>Will you marry me? 💍</h1>
    <div class="buttons">
        <button onclick="nextPage()">A. Yes</button>
        <button onclick="nextPage()">B. A</button>
        <button onclick="nextPage()">C. B</button>
        <button onclick="nextPage()">D. C</button>
    </div>
</div>

<div class="container" id="page2">
    <canvas id="fireworks"></canvas>
    <div class="message">
        💖 Баярлалаа хайраа 100 дахь өдрийн тэнд хүргэе 💖 <br><br>
        Хайр нь зөвшөөрнө гэдэгт итгэлтэй байлаа. <br>
        Хайр нь чамдаа хязгааргүй их хайртай шүү ❤️
    </div>
</div>

<audio id="music" loop>
    <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_c8c8a73467.mp3" type="audio/mp3">
</audio>

<script>
function nextPage() {
    document.getElementById("page1").style.display = "none";
    document.getElementById("page2").style.display = "flex";
    document.getElementById("music").play();
    startFireworks();
}

// Fireworks effect
const canvas = document.getElementById("fireworks");
const ctx = canvas.getContext("2d");
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let particles = [];

function createFirework() {
    let x = Math.random() * canvas.width;
    let y = Math.random() * canvas.height / 2;

    for (let i = 0; i < 50; i++) {
        particles.push({
            x: x,
            y: y,
            dx: (Math.random() - 0.5) * 6,
            dy: (Math.random() - 0.5) * 6,
            life: 100
        });
    }
}

function updateParticles() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    particles.forEach((p, i) => {
        p.x += p.dx;
        p.y += p.dy;
        p.life--;

        ctx.fillStyle = "red";
        ctx.fillRect(p.x, p.y, 3, 3);

        if (p.life <= 0) particles.splice(i, 1);
    });
}

function startFireworks() {
    setInterval(createFirework, 800);
    setInterval(updateParticles, 30);
}
</script>

</body>
</html>
