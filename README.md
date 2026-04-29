<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tools Viral Indonesia</title>

<style>
body {
  font-family: Arial;
  background: linear-gradient(135deg,#141e30,#243b55);
  color: white;
  text-align: center;
  padding: 20px;
}

.container {
  max-width: 400px;
  margin: auto;
}

.card {
  background: rgba(255,255,255,0.1);
  padding: 15px;
  margin: 10px 0;
  border-radius: 15px;
}

button {
  padding: 10px;
  border: none;
  border-radius: 10px;
  margin-top: 10px;
  cursor: pointer;
  background: #00c9ff;
}

.result {
  margin-top: 10px;
  background: rgba(0,0,0,0.3);
  padding: 10px;
  border-radius: 10px;
}
</style>
</head>

<body>

<h2>🔥 Tools Viral Indonesia</h2>

<div class="container">

<!-- BIO WA -->
<div class="card">
<h3>Bio WA Generator</h3>
<input id="nama" placeholder="Masukkan nama"><br>
<button onclick="bio()">Generate</button>
<div class="result" id="bioHasil"></div>
</div>

<!-- CAPTION IG -->
<div class="card">
<h3>Caption IG</h3>
<button onclick="caption()">Generate</button>
<div class="result" id="capHasil"></div>
</div>

<!-- NAMA FF -->
<div class="card">
<h3>Nama FF Keren</h3>
<button onclick="ff()">Generate</button>
<div class="result" id="ffHasil"></div>
</div>

<!-- KATA SAD -->
<div class="card">
<h3>Kata-kata Sad</h3>
<button onclick="sad()">Generate</button>
<div class="result" id="sadHasil"></div>
</div>

</div>

<script>

function bio(){
let nama = document.getElementById("nama").value;
let data = [
`🔥 ${nama} | Fokus cuan`,
`😎 ${nama} | No drama`,
`🚀 ${nama} | Anti gagal`
];
document.getElementById("bioHasil").innerText =
data[Math.floor(Math.random()*data.length)];
}

function caption(){
let data = [
"Diam tapi sukses 😎",
"Pelan tapi pasti 🔥",
"Gagal? itu biasa 💪"
];
document.getElementById("capHasil").innerText =
data[Math.floor(Math.random()*data.length)];
}

function ff(){
let data = [
"Dark•Shadow",
"King々Fire",
"Xx_Ghost_xX",
"Legend亗Pro"
];
document.getElementById("ffHasil").innerText =
data[Math.floor(Math.random()*data.length)];
}

function sad(){
let data = [
"Diamku bukan berarti aku kuat...",
"Capek tapi harus bertahan...",
"Kadang yang setia malah tersakiti..."
];
document.getElementById("sadHasil").innerText =
data[Math.floor(Math.random()*data.length)];
}

</script>

</body>
</html>
