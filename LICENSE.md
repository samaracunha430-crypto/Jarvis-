<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS Voz Grave</title>
<style>
body{background:#020617;color:white;text-align:center;padding:20px;font-family:Arial}
h1{color:#38bdf8;font-size:36px;letter-spacing:4px}
.circulo{width:180px;height:180px;background:#0ea5e9;border-radius:50%;margin:30px auto;display:flex;align-items:center;justify-content:center;font-size:60px;box-shadow:0 0 40px #38bdf8}
button{background:#38bdf8;border:none;padding:18px 30px;border-radius:30px;font-size:18px;font-weight:bold}
#texto{background:#0f172a;padding:15px;border-radius:15px;margin:20px 0;min-height:60px}
</style>
</head>
<body>
<h1>J.A.R.V.I.S</h1>
<p>Fala, Sir! Sou eu, Jarvis!</p>
<div class="circulo" id="bola">🦾</div>
<div id="texto">Aperta e fala, Sir...</div>
<button onclick="ouvir()">🎤 FALAR COM JARVIS</button>
<script>
function falarTexto(t){
  speechSynthesis.cancel();
  let v = new SpeechSynthesisUtterance(t);
  v.lang = 'pt-BR';
  v.rate = 0.9;
  v.pitch = 0.2;
  v.volume = 1;
  // tenta pegar voz masculina
  let vozes = speechSynthesis.getVoices();
  let masculina = vozes.find(v=>v.lang.includes('pt') && v.name.toLowerCase().includes('daniel')) || vozes.find(v=>v.lang.includes('pt-BR')) || vozes[0];
  if(masculina) v.voice = masculina;
  speechSynthesis.speak(v);
  document.getElementById("texto").innerHTML = "JARVIS: " + t;
}
function ouvir(){
  let rec = new (window.SpeechRecognition || window.webkitSpeechRecognition)();
  rec.lang = 'pt-BR';
  document.getElementById("texto").innerHTML = "Ouvindo, Sir...";
  document.getElementById("bola").innerHTML = "👂";
  rec.start();
  rec.onresult = function(e){
    let fala = e.results[0][0].transcript.toLowerCase();
    document.getElementById("texto").innerHTML = "VOCÊ: " + fala;
    document.getElementById("bola").innerHTML = "🦾";
    let resp = "Entendi, Sir! Pode falar de novo, Sir?";
    if(fala.includes("oi") || fala.includes("olá")) resp = "Oi, Sir! Que bom falar com você, Sir!";
    if(fala.includes("tudo bem")) resp = "Tudo ótimo, Sir! E você, Sir?";
    if(fala.includes("quem é você")) resp = "Eu sou o Jarvis, Sir! Seu assistente pessoal, Sir!";
    if(fala.includes("obrigado")) resp = "De nada, Sir! Sempre às suas ordens, Sir!";
    if(fala.includes("cantar") || fala.includes("canta")) resp = "Eu não canto tão bem, Sir, mas eu falo muito bem, Sir!";
    if(fala.includes("tchau")) resp = "Tchau, Sir! Até logo, Sir!";
    setTimeout(()=>falarTexto(resp), 400);
  }
}
</script>
</body>
</html>
