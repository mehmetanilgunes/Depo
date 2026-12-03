<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>İlginç Bilgiler Dünyası</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:linear-gradient(135deg,#0f172a,#1e293b);
    color:white;
    text-align:center;
}

header{
    padding:40px;
}

h1{
    font-size:40px;
    color:#38bdf8;
}

.card{
    background:rgba(255,255,255,0.08);
    margin:20px auto;
    width:85%;
    max-width:700px;
    padding:20px;
    border-radius:15px;
    box-shadow:0 0 15px rgba(0,0,0,0.4);
    transition:0.3s;
}

.card:hover{
    transform:scale(1.03);
}

button{
    background:#38bdf8;
    color:white;
    border:none;
    padding:12px 25px;
    border-radius:10px;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    background:#0ea5e9;
}

#rastgele{
    margin-top:20px;
    font-size:20px;
    color:#facc15;
}

footer{
    margin-top:40px;
    padding:20px;
    color:#cbd5e1;
}
</style>
</head>

<body>

<header>
    <h1>🌍 İlginç Bilgiler Dünyası</h1>
    <p>Bilime, uzaya ve dünyaya dair şaşırtıcı bilgiler!</p>
</header>

<div class="card">
    <h2>🌌 Uzay</h2>
    <p>Bir gün Venüs'te, bir yıldan daha uzundur. Çünkü Venüs kendi ekseni etrafında çok yavaş döner.</p>
</div>

<div class="card">
    <h2>🦈 Hayvanlar</h2>
    <p>Köpekbalıkları dinozorlardan daha eskidir. Yaklaşık 400 milyon yıldır Dünya'da bulunurlar.</p>
</div>

<div class="card">
    <h2>🧠 İnsan Vücudu</h2>
    <p>İnsan beyninde yaklaşık 86 milyar sinir hücresi bulunur.</p>
</div>

<div class="card">
    <h2>🌳 Doğa</h2>
    <p>Dünya üzerindeki ağaç sayısı, Samanyolu Galaksisi'ndeki yıldız sayısından fazladır.</p>
</div>

<div class="card">
    <h2>🎲 Rastgele Bilgi</h2>
    <button onclick="bilgiGetir()">Yeni Bilgi Göster</button>
    <p id="rastgele">Butona bas!</p>
</div>

<footer>
    🚀 Hazırlayan: Meraklı Zihinler
</footer>

<script>
const bilgiler = [
"Bal asla bozulmaz.",
"Ahtapotların 3 kalbi vardır.",
"Bir yıldırım Güneş'in yüzeyinden daha sıcak olabilir.",
"Jüpiter'e 1300'den fazla Dünya sığabilir.",
"Penguenler eşlerine taş hediye edebilir.",
"İnsan DNA'sının yaklaşık %60'ı muzlarla ortaktır.",
"Su ayıları uzayda hayatta kalabilen canlılardır.",
"Dünya'nın çekirdeği Güneş yüzeyine yakın sıcaklıktadır."
];

function bilgiGetir(){
    const rastgele = bilgiler[Math.floor(Math.random()*bilgiler.length)];
    document.getElementById("rastgele").innerText = rastgele;
}
</script>

</body>
</html>
