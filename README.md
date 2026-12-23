
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Bouquet For You 💗</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #ffe4ec, #fff5e8);
  font-family: Georgia, serif;
  text-align: center;
  color: #704653;
  overflow: hidden;
}

.card {
  padding: 28px 18px;
  width: 92%;
  max-width: 420px;
  background: #ffffffdd;
  border-radius: 24px;
  box-shadow: 0 10px 35px #b56b8230;
}

h1 {
  font-size: 27px;
}

.bouquet {
  display: flex;
  justify-content: center;
  align-items: end;
  gap: 4px;
  height: 190px;
  margin: 20px 0;
}

.flower {
  font-size: 48px;
  animation: sway 2s ease-in-out infinite alternate;
  transform-origin: bottom center;
}

.flower:nth-child(2) { animation-delay: .3s; }
.flower:nth-child(3) { animation-delay: .6s; }
.flower:nth-child(4) { animation-delay: .9s; }
.flower:nth-child(5) { animation-delay: .4s; }

@keyframes sway {
  from {
    transform: rotate(-9deg) translateY(3px);
  }
  to {
    transform: rotate(9deg) translateY(-8px);
  }
}

.message {
  font-size: 17px;
  line-height: 1.7;
  margin: 18px 5px;
}

button {
  border: none;
  border-radius: 30px;
  padding: 12px 24px;
  background: #d87591;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

#surprise {
  display: none;
  margin-top: 18px;
  line-height: 1.7;
}

.credit {
  font-size: 11px;
  opacity: .65;
  margin-top: 25px;
}
</style>
</head>

<body>

<div class="card">

  <h1>A Bouquet For You 💗</h1>

  <div class="bouquet">
    <span class="flower">🌷</span>
    <span class="flower">🌹</span>
    <span class="flower">🌻</span>
    <span class="flower">🌸</span>
    <span class="flower">🌷</span>
  </div>

  <div class="message">
    Made especially for you.<br>
    Every flower carries a little love.
  </div>

  <button onclick="showSurprise()">
    Open your surprise 💌
  </button>

  <div id="surprise">
    You make my world more beautiful.<br>
    I hope these flowers make you smile.<br><br>
    With love,<br>
    Your Name ❤️
  </div>

  <div class="credit">
    Original bouquet concept by Red Ivan Clay.
  </div>

</div>

<script>
function showSurprise() {
  document.getElementById("surprise").style.display = "block";
}
</script>

</body>
</html>
# My-simple-bouquet-for-you