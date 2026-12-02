<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Harcama Takip</title>
<style>
body{font-family:sans-serif;background:#0f172a;color:white;padding:20px;text-align:center}
input,button{padding:12px;margin:5px;border-radius:10px;border:none;width:90%;max-width:300px}
button{background:#22c55e;color:white;font-weight:bold}
.kutu{background:#1e293b;padding:15px;border-radius:15px;margin:10px auto;max-width:320px;text-align:left}
</style>
</head>
<body>
<h1>💰 Harcama Takip</h1>
<h2 id="toplam">Toplam: 0 TL</h2>
<input id="ad" placeholder="Ne aldın? Örn: Döner">
<input id="tutar" type="number" placeholder="Kaç TL?">
<br>
<button onclick="ekle()">Ekle</button>
<button onclick="temizle()" style="background:#ef4444">Temizle</button>
<div id="liste"></div>
<script>
let liste=JSON.parse(localStorage.getItem('harcama')||'[]');
function goster(){
 let t=0; let h='';
 liste.forEach((x,i)=>{t+=x.tutar; h+=`<div class="kutu">${x.ad} - ${x.tutar} TL</div>`});
 document.getElementById('toplam').innerText='Toplam: '+t+' TL';
 document.getElementById('liste').innerHTML=h;
}
function ekle(){
 let ad=document.getElementById('ad').value;
 let tutar=Number(document.getElementById('tutar').value);
 if(!ad||!tutar) return alert('Boş bırakma!');
 liste.push({ad,tutar}); localStorage.setItem('harcama',JSON.stringify(liste));
 document.getElementById('ad').value=''; document.getElementById('tutar').value=''; goster();
}
function temizle(){liste=[]; localStorage.removeItem('harcama'); goster();}
goster();
</script>
</body>
</html>
