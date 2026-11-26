<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JARVIS 4.1 - CORRIGIDO</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box}
  body{background:#000;color:#fff;font-family:Arial;text-align:center}
  .top{background:linear-gradient(180deg,#7a0000,#000);padding:15px;border-bottom:3px solid #FFD700}
  .top h1{color:#FFD700;font-size:30px;letter-spacing:5px;text-shadow:0 0 20px #FFD700}
  .perfil{display:flex;align-items:center;gap:10px;background:#111;margin:10px 15px;padding:10px;border-radius:15px;border:1px solid #FFD700;text-align:left}
  .avatar{width:55px;height:55px;border-radius:50%;background:#FFD700;color:#000;font-size:30px;display:flex;align-items:center;justify-content:center;border:2px solid #fff}
  .perfil b{color:#FFD700}
  .perfil span{font-size:12px;color:#aaa}
  .ironman{width:270px;height:270px;margin:10px auto;border-radius:25px;background:linear-gradient(180deg,#FFD700,#B80000);border:3px solid #FFD700;box-shadow:0 0 60px #FFD700;position:relative;overflow:hidden}
  .capacete{position:absolute;top:20px;left:35px;right:35px;bottom:20px;background:linear-gradient(180deg,#d4af37,#a80000);border-radius:50% 50% 45% 45%;border:3px solid #7a0000}
  .olhos{position:absolute;top:85px;left:0;right:0;display:flex;justify-content:center;gap:30px}
  .olho{width:55px;height:28px;background:#00e5ff;border-radius:50%;box-shadow:0 0 25px #00e5ff,0 0 50px #fff;border:2px solid #003a4d}
  .boca{position:absolute;bottom:55px;left:50%;transform:translateX(-50%);width:110px;height:10px;background:#5a0000;border-radius:10px;border:1px solid #FFD700}
  .ironman.falando .boca{animation:boca .25s infinite}
  @keyframes boca{0%{height:8px}50%{height:18px}100%{height:8px}}
  .ironman.falando{animation:tremer .12s infinite}
  @keyframes tremer{0%{transform:scale(1)}50%{transform:scale(1.02)}100%{transform:scale(1)}}
  .barra{position:absolute;bottom:0;left:0;right:0;background:rgba(0,0,0,.85);padding:8px;font-size:12px;color:#FFD700;z-index:5}
  #status{background:#1a0000;margin:10px 15px;padding:10px;border-radius:12px;border:1px solid #FFD700;color:#FFD700;font-size:12px}
  #chat{height:230px;overflow-y:auto;background:#0a0a0a;margin:0 15px;padding:12px;border-radius:15px;text-align:left;border:1px solid #333}
  .msg{padding:10px;margin:7px 0;border-radius:12px;font-size:15px}
  .j{background:#2a0000;border-left:4px solid #FFD700}
  .u{background:#FFD700;color:#000;margin-left:25px;text-align:right}
  .botoes{display:flex;gap:7px;justify-content:center;flex-wrap:wrap;padding:10px}
  button{padding:11px 13px;border-radius:20px;border:none;font-weight:bold}
  .mic{background:#ff0000;color:#fff}
  .acao{background:#2a0000;color:#FFD700;border:1px solid #FFD700}
  .input-area{display:flex;gap:8px;padding:0 15px 20px}
  input{flex:1;padding:13px;border-radius:25px;border:2px solid #FFD700;background:#111;color:#fff;outline:none}
  .send{background:#FFD700;color:#000;padding:13px 18px}
  .nomeBox{background:#111;margin:10px 15px;padding:15px;border-radius:15px;border:1px solid #FFD700}
  .nomeBox input{width:100%;margin-top:8px}
  .nomeBox button{width:100%;margin-top:8px;background:#FFD700}
</style>
</head>
<body>
<div class="top"><h1>J.A.R.V.I.S. 4.1</h1><p>CORRIGIDO • STARK INDUSTRIES • MANAUS</p></div>
<div class="perfil"><div class="avatar">🦸</div><div><b id="nomeExibir">NOVO VINGADOR</b><br><span id="cargo">Recruta Stark • Manaus - AM</span></div><div style="margin-left:auto;text-align:right"><b style="color:#00ff00">● ONLINE</b><br><span id="hora">--:--</span></div></div>
<div class="ironman" id="face"><div class="capacete"></div><div class="olhos"><div class="olho"></div><div class="olho"></div></div><div class="boca"></div><div class="barra">⚡ ARMADURA 100% • REATOR 100% • SIR ONLINE</div></div>
<div id="status">🎤 APERTE O MICROFONE E FALE, SIR | 🔊 VOZ ATIVADA</div>
<div class="nomeBox" id="nomeBox"><b style="color:#FFD700">QUAL É SEU NOME, SIR?</b><br><input id="inputNome" placeholder="Ex: Gabriel, Pedro..."><button onclick="salvarNome()">SALVAR MEU NOME • ATIVAR JARVIS</button></div>
<div id="chat"></div>
<div class="botoes"><button class="mic" onclick="ouvir()">🎤 FALAR</button><button class="acao" onclick="cmd('voar')">🚀 VOAR</button><button class="acao" onclick="cmd('atacar')">💥 ATACAR</button><button class="acao" onclick="cmd('dinheiro')">💰 DINHEIRO</button><button class="acao" onclick="cmd('piada')">😂 PIADA</button></div>
<div class="input-area"><input id="txt" placeholder="Fale com o Jarvis, Sir..."><button class="send" onclick="falar()">➤</button></div>
<script>
let nome=localStorage.getItem('jarvis_nome')||'';let chat=document.getElementById('chat'),face=document.getElementById('face');
if(nome){document.getElementById('nomeBox').style.display='none';document.getElementById('nomeExibir').innerText=nome.toUpperCase();document.getElementById('cargo').innerText='Homem de Ferro de Manaus • Vingador';}
function add(t,c){let d=document.createElement('div');d.className='msg '+c;d.innerHTML=t;chat.appendChild(d);chat.scrollTop=9999}
function voz(texto){face.classList.add('falando');let u=new SpeechSynthesisUtterance(texto);u.lang='pt-BR';u.rate=1.05;u.pitch=0.5;u.onend=()=>face.classList.remove('falando');speechSynthesis.speak(u);}
function salvarNome(){let v=document.getElementById('inputNome').value.trim();if(!v){alert('Digite seu nome, Sir!');return;}nome=v;localStorage.setItem('jarvis_nome',nome);document.getElementById('nomeBox').style.display='none';document.getElementById('nomeExibir').innerText=nome.toUpperCase();document.getElementById('cargo').innerText='Homem de Ferro de Manaus • Vingador';let msg='Muito prazer, '+nome+', Sir! A armadura é sua, '+nome+'!';add(msg,'j');voz(msg);}
function responder(orig){let t=orig.toLowerCase();let n=nome||'Sir';let r='Sim, '+n+', Sir. Ordem recebida!';if(t.includes('oi')||t.includes('ola'))r='Olá, '+n+'! Que bom te ver, Sir. Você é o melhor Vingador de Manaus, '+n+'!';else if(t.includes('dinheiro'))r=n+', venda capinha no WhatsApp. Compra por 10 e vende por 30, '+n+'. Quer o plano?';else if(t.includes('voar'))r='Voando, '+n+'! 500 por hora sobre Manaus! Segura, '+n+'!';else if(t.includes('atacar'))r='Repulsor ativado, '+n+'! Piuuu! Inimigo destruído, '+n+'!';else if(t.includes('piada'))r=n+', por que o Thanos não usa Shopee? Porque queria apagar metade do carrinho!';else if(t.includes('meu nome'))r='Seu nome é '+n+', Sir. O melhor Vingador de Manaus!';else if(t.includes('tchau'))r='Até logo, '+n+'. Vou ficar te esperando, '+n+'!';add(r,'j');voz(r);}
function falar(){let i=document.getElementById('txt');let v=i.value;if(!v)return;add(v,'u');i.value='';setTimeout(()=>responder(v),300);}
function cmd(c){add(c,'u');responder(c);}
function ouvir(){if(!('webkitSpeechRecognition' in window||'SpeechRecognition' in window)){alert('Digite, Sir.');return;}let Rec=window.SpeechRecognition||window.webkitSpeechRecognition;let rec=new Rec();rec.lang='pt-BR';rec.onresult=(e)=>{let texto=e.results[0][0].transcript;add(texto,'u');responder(texto);};rec.start();}
setInterval(()=>{document.getElementById('hora').innerText=new Date().toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'});},1000);
if(!nome){add('Olá, Sir. Sou o J.A.R.V.I.S. 4.1 CORRIGIDO. Me fala seu nome ali em cima, Sir!','j');}else{add('Olá, '+nome+', Sir. Bem-vindo de volta, '+nome+'!','j');}
document.getElementById('txt').addEventListener('keypress',e=>{if(e.key==='Enter')falar()});
</script>
</body>
</html>
