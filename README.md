<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentina ❤️</title>

<style>
  * { box-sizing: border-box; }

  body {
    margin: 0;
    min-height: 100vh;
    font-family: 'Georgia', serif;
    background: linear-gradient(135deg, #fde2e4, #fadadd);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 18px;
    overflow-x: hidden;
    color: #5a1f1f;
  }

  .card {
    background: rgba(255,255,255,0.97);
    width: 100%;
    max-width: 420px;
    padding: 34px 26px;
    border-radius: 28px;
    text-align: center;
    box-shadow: 0 25px 50px rgba(0,0,0,0.18);
    animation: fadeIn 1.6s ease;
    position: relative;
    z-index: 2;
  }

  .heart {
    font-size: 2.8em;
    animation: beat 1.4s infinite;
  }

  h1 {
    margin: 12px 0;
    font-size: 2.1em;
  }

  p {
    font-size: 1.05em;
    line-height: 1.7;
    margin: 14px 0;
  }

  .buttons {
    margin-top: 28px;
    display: flex;
    gap: 14px;
  }

  button {
    flex: 1;
    padding: 15px 0;
    border-radius: 35px;
    border: none;
    font-size: 1em;
    cursor: pointer;
    transition: transform 0.25s ease;
  }

  #yes {
    background: #e63946;
    color: white;
    animation: pulse 1.6s infinite;
  }

  #no {
    background: #ffe3e6;
    color: #5a1f1f;
  }

  #message {
    display: none;
    margin-top: 24px;
    font-size: 1.2em;
    animation: glow 1.5s infinite alternate;
  }

  .floating-heart {
    position: absolute;
    font-size: 1.2em;
    animation: floatUp linear infinite;
    opacity: 0.65;
    pointer-events: none;
  }

  @keyframes beat {
    0%,100% { transform: scale(1); }
    50% { transform: scale(1.15); }
  }

  @keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.07); }
    100% { transform: scale(1); }
  }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(18px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @keyframes floatUp {
    from { transform: translateY(110vh); }
    to { transform: translateY(-10vh); }
  }

  @keyframes glow {
    from { text-shadow: 0 0 5px #ffb3c1; }
    to { text-shadow: 0 0 18px #ff4d6d; }
  }
</style>
</head>

<body>

<div class="card">
  <div class="heart">❤️</div>

  <h1>Valentina</h1>

  <p>
    No sé muy bien en qué momento pasó,  
    pero de a poco te fuiste convirtiendo  
    en alguien que me hace sonreír sin darme cuenta.
  </p>

  <p>
    Me gusta cómo hablas, cómo miras,  
    y cómo incluso en los días normales  
    logras que todo se sienta un poco menos pesado.
  </p>

  <p>
    Este <strong>14 de febrero</strong> no te ofrezco nada exagerado,  
    solo tiempo, risas, algo rico para comer  
    y probablemente algún momento incómodo  
    que después nos dé risa recordar.
  </p>

  <p><strong>Entonces… ¿te gustaría ser mi cita?</strong></p>

  <div class="buttons">
    <button id="yes">Sí, obvio ❤️</button>
    <button id="no">No gracias 😌</button>
  </div>

  <div id="message">
    ✨ Sabía que dirías que sí ✨<br>
    Prometo cuidarte, hacerte reír  
    y que este 14 sea especial.
  </div>
</div>

<script>
  const noBtn = document.getElementById("no");
  const yesBtn = document.getElementById("yes");
  const message = document.getElementById("message");

  noBtn.addEventListener("touchstart", moveNo);
  noBtn.addEventListener("mouseover", moveNo);

  function moveNo() {
    const x = Math.random() * 120 - 60;
    const y = Math.random() * 80 - 40;
    noBtn.style.transform = `translate(${x}px, ${y}px)`;
  }

  yesBtn.addEventListener("click", () => {
    message.style.display = "block";
    yesBtn.style.display = "none";
    noBtn.style.display = "none";
    createHearts(30);
    createHearts(30);
  });

  function createHearts(amount) {
    for (let i = 0; i < amount; i++) {
      const heart = document.createElement("div");
      heart.className = "floating-heart";
      heart.innerHTML = "❤️";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.animationDuration = (5 + Math.random() * 4) + "s";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 9000);
    }
  }

  setInterval(() => createHearts(1), 900);
</script>

</body>
</html>
