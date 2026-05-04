# vikas<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Valentine ❤️</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #ff6a88, #ff99ac);
  color: white;
  text-align: center;
  overflow-x: hidden;
}

header {
  padding: 60px 20px;
}

h1 {
  font-size: 3em;
}

.heart {
  font-size: 60px;
  animation: beat 1s infinite;
}

@keyframes beat {
  0%,100% { transform: scale(1); }
  50% { transform: scale(1.3); }
}

.section {
  padding: 40px 20px;
}

.card {
  background: rgba(255,255,255,0.2);
  margin: 20px auto;
  padding: 25px;
  border-radius: 20px;
  max-width: 500px;
  backdrop-filter: blur(10px);
}

button {
  padding: 12px 25px;
  border: none;
  border-radius: 25px;
  background: white;
  color: #ff4d6d;
  font-size: 16px;
  cursor: pointer;
  margin-top: 10px;
}

button:hover {
  background: #ffe6ea;
}

#letter {
  display: none;
  margin-top: 20px;
  font-style: italic;
}

footer {
  margin-top: 40px;
  padding: 20px;
  opacity: 0.8;
}

/* floating hearts */
.heart-float {
  position: fixed;
  bottom: -10px;
  font-size: 20px;
  animation: floatUp 6s linear infinite;
}

@keyframes floatUp {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(-100vh); opacity: 0; }
}
</style>
</head>

<body>

<header>
  <h1>Happy Valentine’s Day ❤️</h1>
  <div class="heart">💖</div>
  <p>For someone very special 💕</p>
</header>

<div class="section">
  <div class="card">
    <h2>💌 Love Message</h2>
    <p id="message">Click below to see something sweet</p>
    <button onclick="showMessage()">Show Message</button>
  </div>

  <div class="card">
    <h2>📜 A Letter For You</h2>
    <button onclick="showLetter()">Open Letter</button>
    <p id="letter">
      From the moment I met you, everything felt different.  
      You make ordinary days magical and my heart so full.  
      I’m grateful for you today and always ❤️
    </p>
  </div>

  <div class="card">
    <h2>🎶 Music</h2>
    <button onclick="playMusic()">Play Romantic Music</button>
    <audio id="music" src="https://www.bensound.com/bensound-music/bensound-romantic.mp3"></audio>
  </div>
</div>

<footer>
  Made with ❤️ just for you
</footer>

<script>
function showMessage() {
  const messages = [
    "You are my forever ❤️",
    "I love you more than words 💕",
    "You make my world brighter ✨",
    "My heart belongs to you 💖",
    "You are my dream come true 🌹"
  ];
  const random = Math.floor(Math.random() * messages.length);
  document.getElementById("message").innerText = messages[random];
}

function showLetter() {
  document.getElementById("letter").style.display = "block";
}

function playMusic() {
  document.getElementById("music").play();
}

/* floating hearts effect */
setInterval(() => {
  const heart = document.createElement("div");
  heart.className = "heart-float";
  heart.innerText = "💖";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = (Math.random() * 20 + 10) + "px";
  document.body.appendChild(heart);

  setTimeout(() => {
    heart.remove();
  }, 6000);
}, 500);
</script>

</body>
</html>
