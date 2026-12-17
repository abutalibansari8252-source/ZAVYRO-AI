
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZAVYRO AI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#070b16;color:white;font-family:Arial,sans-serif}
header{text-align:center;padding:35px 15px;background:#101a30}
h1{font-size:36px;color:#55d9ff;margin:5px}
header p{color:#aabbd3}
main{max-width:650px;margin:auto;padding:20px}
.card{background:#131e34;padding:22px;margin:18px 0;border:1px solid #263c60;border-radius:18px}
h2{color:#64dfff}
textarea{width:100%;height:110px;padding:13px;border-radius:10px;background:#080f20;color:white;border:1px solid #456080;font-size:16px}
button{background:linear-gradient(90deg,#087de0,#7356ee);color:white;border:0;padding:13px 22px;border-radius:10px;font-size:16px;font-weight:bold}
footer{text-align:center;padding:25px;color:#8494ad}
</style>
</head>
<body>
<header>
<h1>👑 ZAVYRO AI</h1>
<p>Dream Big. Create Beyond Limits.</p>
</header>
<main>
<div class="card">
<h2>✨ AI Prompt Generator</h2>
<textarea id="idea" placeholder="Enter your creative idea..."></textarea>
<br><br>
<button onclick="generate()">Generate Prompt</button>
<p id="result"></p>
</div>
<div class="card">
<h2>🎬 AI Video Creator</h2>
<p>Create amazing video concepts with AI.</p>
<button onclick="alert('Coming Soon!')">Explore</button>
</div>
<div class="card">
<h2>📝 Caption Generator</h2>
<p>Make your social media captions shine.</p>
<button onclick="alert('Coming Soon!')">Explore</button>
</div>
</main>
<footer>© 2026 ZAVYRO AI | All Rights Reserved</footer>
<script>
function generate(){
let idea=document.getElementById('idea').value.trim();
if(!idea){alert('Please enter your idea');return;}
document.getElementById('result').innerText='Your idea: '+idea;
}
</script>
</body>
</html>
