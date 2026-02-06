<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Ria 💖</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ffb6c1, #ffc0cb);
      font-family: 'Segoe UI', sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .container {
      text-align: center;
    }

    h1 {
      color: #b30059;
      font-size: 2.5rem;
      margin-bottom: 40px;
    }

    button {
      font-size: 1.2rem;
      padding: 15px 35px;
      border: none;
      border-radius: 40px;
      cursor: pointer;
      transition: transform 0.2s;
    }

    #yesBtn {
      background: #ff3366;
      color: white;
      margin-right: 20px;
    }

    #noBtn {
      background: #fff;
      color: #ff3366;
      position: absolute;
    }

    /* YES PAGE */
    .yes-page {
      display: none;
      height: 100vh;
      width: 100vw;
      background: radial-gradient(circle, #ffccd5, #ff8fab);
      position: absolute;
      top: 0;
      left: 0;
      align-items: center;
      justify-content: center;
      flex-direction: column;
    }

    .heart {
      width: 150px;
      height: 150px;
      background: red;
      position: relative;
      transform: rotate(-45deg);
      animation: pulse 1.2s infinite;
      margin-bottom: 20px;
    }

    .heart::before,
    .heart::after {
      content: "";
      width: 150px;
      height: 150px;
      background: red;
      border-radius: 50%;
      position: absolute;
    }

    .heart::before {
      top: -75px;
      left: 0;
    }

    .heart::after {
      left: 75px;
      top: 0;
    }

    @keyframes pulse {
      0% { transform: scale(1) rotate(-45deg); }
      50% { transform: scale(1.15) rotate(-45deg); }
      100% { transform: scale(1) rotate(-45deg); }
    }

    .message {
      color: #b30059;
      font-size: 2rem;
      font-weight: bold;
    }

    canvas {
      position: absolute;
      top: 0;
      left: 0;
      pointer-events: none;
    }

    iframe {
      display: none;
    }
  </style>
</head>
<body>

  <div class="container" id="questionPage">
    <h1>Ria, will you be my Valentine? 💖</h1>
    <button id="yesBtn">Yes ❤️</button>
    <button id="noBtn">No 😒</button>
  </div>

  <div class="yes-page" id="yesPage">
    <canvas id="confetti"></canvas>
    <div class="heart"></div>
    <div class="message">I found my forever 💕</div>

    <!-- Music -->
    <iframe
      id="music"
      width="0"
      height="0"
      src=""
      allow="autoplay"
    ></iframe>
  </div>

  <script>
    const noBtn = document.getElementById("noBtn");
    const yesBtn = document.getElementById("yesBtn");
    const questionPage = document.getElementById("questionPage");
    const yesPage = document.getElementById("yesPage");
    const music = document.getElementById("music");

    noBtn.style.top = "60%";
    noBtn.style.left = "55%";

    function moveNo() {
      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 50);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    }

    noBtn.addEventListener("mouseover", moveNo);
    noBtn.addEventListener("click", moveNo);

    yesBtn.addEventListener("click", () => {
      questionPage.style.display = "none";
      yesPage.style.display = "flex";

      // Play song
      music.src =
        "https://www.youtube.com/embed/GxldQ9eX2wo?autoplay=1";

      startConfetti();
    });

    // CONFETTI
    const canvas = document.getElementById("confetti");
    const ctx = canvas.getContext("2d");
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    let pieces = [];

    function startConfetti() {
      for (let i = 0; i < 300; i++) {
        pieces.push({
          x: Math.random() < 0.5 ? 0 : canvas.width,
          y: Math.random() < 0.5 ? 0 : canvas.height,
          vx: (Math.random() - 0.5) * 6,
          vy: (Math.random() - 0.5) * 6,
          size: Math.random() * 6 + 4,
          color: `hsl(${Math.random() * 360}, 100%, 70%)`
        });
      }
      requestAnimationFrame(updateConfetti);
    }

    function updateConfetti() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      pieces.forEach(p => {
        p.x += p.vx;
        p.y += p.vy;
        ctx.fillStyle = p.color;
        ctx.fillRect(p.x, p.y, p.size, p.size);
      });
      requestAnimationFrame(updateConfetti);
    }
  </script>

</body>
</html>
