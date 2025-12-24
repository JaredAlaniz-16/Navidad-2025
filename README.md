<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nuestra Primera Navidad 🎄</title>

<style>
body {
    margin: 0;
    height: 100vh;
    background: linear-gradient(#0f2a2e, #143d42);
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    color: white;
}

/* LUCES NAVIDEÑAS */
body::before {
    content: "";
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 60px;
    background: repeating-linear-gradient(
        90deg,
        red 0 15px,
        green 15px 30px,
        gold 30px 45px
    );
    box-shadow: 0 0 20px rgba(255,255,255,0.4);
    z-index: 1;
}

/* TARJETA */
.card {
    background: rgba(255,255,255,0.15);
    backdrop-filter: blur(12px);
    padding: 40px;
    border-radius: 28px;
    max-width: 480px;
    width: 90%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    z-index: 2;
}

button {
    margin-top: 25px;
    padding: 14px 30px;
    border-radius: 30px;
    border: none;
    background: #e63946;
    color: white;
    font-size: 1.1rem;
    cursor: pointer;
}

/* NIEVE + FOTOS */
.fall-item {
    position: absolute;
    top: -120px;
    pointer-events: none;
    animation: fall linear infinite;
    opacity: 0.9;
}

.fall-item img {
    width: 60px;
    height: 60px;
    object-fit: cover;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.4);
}

@keyframes fall {
    from { transform: translateY(-120px) rotate(0deg); }
    to { transform: translateY(110vh) rotate(15deg); }
}

/* VIDEO */
#videoContainer {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.85);
    justify-content: center;
    align-items: center;
    z-index: 10;
}

video {
    max-width: 90%;
    max-height: 90%;
    border-radius: 20px;
}
</style>
</head>

<body>

<div class="card" id="card">
    <h1>🎄 NUESTRA PRIMER NAVIDAD 🎄</h1>
    <p>Para ti ❤️</p>
    <button onclick="abrirRegalo()">Abrir regalo 🎁</button>
</div>

<div id="videoContainer">
    <video controls playsinline>
        <source src="video.mp4" type="video/mp4">
    </video>
</div>

<script>
/* 🔴 FOTOS QUE VAN CAYENDO */
const fotos = [
    "foto1.jpg",
    "foto2.jpg",
    "foto3.jpg",
    "foto4.jpg",
    "foto5.jpg",
    "foto6.jpg"
];

for (let i = 0; i < 25; i++) {
    const item = document.createElement("div");
    item.className = "fall-item";
    item.style.left = Math.random() * 100 + "vw";
    item.style.animationDuration = (Math.random() * 15 + 20) + "s";

    if (Math.random() < 0.7) {
        item.innerHTML = "❄️";
        item.style.fontSize = (Math.random() * 14 + 18) + "px";
    } else {
        const img = document.createElement("img");
        img.src = fotos[Math.floor(Math.random() * fotos.length)];
        item.appendChild(img);
    }
    document.body.appendChild(item);
}

/* 🎁 BOTÓN */
function abrirRegalo() {
    document.getElementById("card").style.display = "none";

    setTimeout(() => {
        const final = document.createElement("div");
        final.className = "fall-item";
        final.style.left = "50vw";
        final.style.animationDuration = "6s";

        const img = document.createElement("img");
        img.src = "foto_final.jpg"; // 🔴 FOTO ESPECIAL
        img.style.width = "120px";
        final.appendChild(img);

        document.body.appendChild(final);

        setTimeout(() => {
            document.getElementById("videoContainer").style.display = "flex";
        }, 6000);
    }, 1000);
}
</script>

</body>
</html>
