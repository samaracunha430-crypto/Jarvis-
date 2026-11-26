<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS V3</title>
<style>
body{background:#020617;color:white;padding:15px;font-family:Arial;text-align:center}
h1{color:#38bdf8;font-size:32px;letter-spacing:4px}
.circulo{width:150px;height:150px;background:#0ea5e9;border-radius:50%;margin:20px auto;display:flex;align-items:center;justify-content:center;font-size:55px;box-shadow:0 0 40px #38bdf8}
button{background:#38bdf8;border:none;padding:16px 26px;border-radius:30px;font-size:17px;font-weight:bold;margin:5px}
#texto{background:#0f172a;padding:15px;border-radius:15px;margin:15px 0;min-height:55px;text-align:left}
select{width:100%;padding:12px;border-radius:10px;margin-top:10px}
.acordes{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;margin-top:10px}
.acordes div{background:#1e293b;border:1px solid #38bdf8;padding:10px 2px;border-radius:10px;font-weight:bold;font-size:13px}
</style>
</head>
<body>
<h1>J.A.R.V.I.S V3</h1>
<p>Fala, Sir! Versão 3, Sir!</p>
<div class="circulo" id="bola">🦾</div>
<div id="texto">Oi, Sir! Aperta o botão e fala comigo, Sir!</div>
<button onclick="ouvir()">🎤 FALAR</button>
<button onclick="falarTexto('Oi, Sir! Eu sou o Jarvis versão três, Sir! Tudo bem, Sir?')">🔊 TESTAR VOZ</button>

<h3 style="color:#38bdf8;margin-top:20px">🎸 CAMPO HARMÔNICO</h3>
<select id="tom" onchange="mostrar()">
<option value="C">C Maior</option><option value="G">G Maior</option><option value="D">D Maior</option><option value="A">A Maior</option><option value="E">E Maior</option><option value="F">F Maior</option><option value="Am">Am Menor</option><option value="Em">Em Menor</option><option value="Dm">Dm Menor</option><option value="Bm">Bm Menor</option>
</select>
<div class="acordes" id="resultado"></div>

<script>
const campos={"C":["C","Dm","Em","F","G","Am","B°"],"G":["G","Am","Bm","C","D","Em","F#°"],"D":["D","Em","F#m","G","A","Bm","C#°"],"A":["A","Bm","C#m","D","E","F#m","G#°"],"E":["E","F#m","G#m","A","B","C#m","D#°"],"F":["F","Gm","Am","Bb","C","Dm","E°"],"Am":["Am","B°","C","Dm","Em","F","G"],"Em":["Em","F#°","G","Am","Bm","C","D"],"Dm":["Dm","E°","F","Gm","Am","Bb","C"],"Bm":["Bm","C#°","D","Em","F#m","G","A"]};
function mostrar(){let t=document.getElementById("tom").value;let r=document.getElementById("resultado");r.innerHTML="";campos[t].forEach(a=>{r.innerHTML+=`<div>${a}</div>`;});}
mostrar();
function falarTexto(t){
  speechSynthesis.cancel();
  let v=new SpeechSynthesisUtterance(t);
  v.lang='pt-BR'; v.rate=0.9; v.pitch=0.2; v.volume=1;
  let vozes=speechSynthesis.getVoices();
  let m=vozes.find(x=>x.lang.includes('pt'))||vozes[0];
  if(m) v.voice=m;
  speechSynthesis.speak(v);
  document.getElementById("texto").innerHTML="JARVIS: "+t;
}
function ouvir(){
  let rec=new (window.SpeechRecognition||window.webkitSpeechRecognition)();
  rec.lang='pt-BR';
  document.getElementById("texto").innerHTML="Ouvindo, Sir...";
  document.getElementById("bola").innerHTML="👂";
  rec.start();
  rec.onresult=function(e){
    let fala=e.results[0][0].transcript.toLowerCase();
    document.getElementById("bola").innerHTML="🦾";
    let resp="Entendi, Sir! Fala de novo, Sir?";
    if(fala.includes("oi")||fala.includes("olá")) resp="Oi, Sir! Versão três, Sir! Muito melhor, Sir!";
    if(fala.includes("tudo bem")) resp="Tudo ótimo, Sir! E você, Sir?";
    if(fala.includes("quem é você")) resp="Eu sou o Jarvis versão três, Sir! Seu assistente, Sir!";
    if(fala.includes("obrigado")) resp="De nada, Sir! Sempre às ordens, Sir!";
    if(fala.includes("tom")||fala.includes("acorde")) resp="Escolhe o tom aqui embaixo, Sir! Já mostro os acordes, Sir!";
    if(fala.includes("canta")) resp="Lá lá lá, Sir! Brincadeira, Sir! Eu falo melhor que canto, Sir!";
    if(fala.includes("tchau")) resp="Tchau, Sir! Até a versão quatro, Sir!";
    setTimeout(()=>falarTexto(resp),400);
  }
}
</script>
</body>
</html>
