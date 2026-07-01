<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UBSI Pontianak</title>

<link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css">
<link rel="stylesheet" href="https://unpkg.com/leaflet-routing-machine/dist/leaflet-routing-machine.css">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#f4f6f9;
}

/* Navbar */
header{
    background:#fff;
    box-shadow:0 2px 10px rgba(0,0,0,0.1);
    position:sticky;
    top:0;
    z-index:100;
}

.navbar{
    width:90%;
    margin:auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px 0;
}

.logo{
    font-size:24px;
    font-weight:bold;
    color:#0056b3;
}

.nav-links{
    display:flex;
    list-style: none;
}

.nav-links li{
    margin-left:25px;
}

.nav-links a{
    text-decoration:none;
    color:#333;
    font-weight:600;
}

.nav-links a:hover{
    color:#0056b3;
}

/* Hero */
.hero{
    width:90%;
    margin:25px auto;
    height:530px;
    border-radius:15px;
    overflow:hidden;
    position:relative;
    box-shadow:0 30px 50px rgba(0,0,0,.3);
}

.hero img{
    width:100%;
    height:100%;
    object-fit:cover;
}

.hero-content{
    position:absolute;
    top:0;
    left:0;
    width:60%;
    height:100%;
    background:linear-gradient(
        to right,
        rgba(0,61,130,.85),
        rgba(0,61,130,.6),
        rgba(0,61,130,0)
    );
}

.hero-content h1{
    position:absolute;
    top:40%;
    left:40px;
    color:white;
}

.hero-content p{
    position:absolute;
    top:50%;
    left:40px;
    color:white;
}

.container{
    width:90%;
    margin:auto;
}

.info-section{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:25px;
    margin-top:100px;
}

.card{
    background:white;
    padding:25px;
    border-radius:15px;
    box-shadow:0 3px 15px rgba(0,0,0,.1);
}

.card h2{
    text-align:center;
    margin-bottom:20px;
    color:#003d82;
}

/* MAPS */
.maps-section{
    margin-top:70px;
}

.maps-section h2{
    text-align:center;
    color:#003d82;
    margin-bottom:20px;
}

.route-form{
    display:flex;
    gap:10px;
    flex-wrap:wrap;
    margin-bottom:20px;
}

.route-form input{
    flex:1;
    min-width:250px;
    padding:12px;
    border:1px solid #ddd;
    border-radius:8px;
}

.route-form button{
    padding:12px 20px;
    border:none;
    background:#0056b3;
    color:white;
    border-radius:8px;
    cursor:pointer;
}

#map{
    height:500px;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 3px 15px rgba(0,0,0,.15);
}

/* Gallery */
.gallery{
    margin-top:80px;
}

.gallery h2{
    text-align:center;
    color:#003d82;
    margin-bottom:25px;
}

.gallery-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.gallery-item{
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 3px 15px rgba(0,0,0,.1);
}

.gallery-image{
    height:220px;
    background:#ddd;
    display:flex;
    justify-content:center;
    align-items:center;
    overflow:hidden;
}

.gallery-image img{
    width:100%;
    height:100%;
    object-fit:contain;
}

footer{
    background:#003d82;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:50px;
}

@media(max-width:768px){

    .info-section{
        grid-template-columns:1fr;
    }

    .hero{
        height:400px;
    }

    .hero-content{
        width:100%;
    }
}
</style>
</head>
<body>

<header>
    <div class="navbar">
        <div class="logo">UBSI Pontianak</div>

        <ul class="nav-links">
            <li><a href="#beranda">Beranda</a></li>
            <li><a href="#peta">Peta</a></li>
            <li><a href="#galeri">Galeri</a></li>
        </ul>
    </div>
</header>

<section class="hero" id="beranda">
    <img src="img/kampus.jpg" alt="Kampus">

    <div class="hero-content">
        <h1>Selamat Datang di UBSI Pontianak</h1>
        <p>Kampus Digital Kreatif yang siap membangun generasi profesional.</p>
    </div>
</section>

<div class="container">

    <!-- PETA -->
    <section class="maps-section" id="peta">

        <h2>Peta & Rute Lokasi</h2>

        <div class="route-form">
            <input type="text" id="start" placeholder="Lokasi Awal">
            <input type="text" id="end" placeholder="Lokasi Tujuan">
            <button onclick="showRoute()">Cari Rute</button>
        </div>

        <div id="map"></div>

    </section>

    <!-- GALERI -->
    <section class="gallery" id="galeri">

        <h2>Galeri Kampus</h2>

        <div class="gallery-grid">

            <div class="gallery-item">
                <div class="gallery-image">
                    <img src="img/Aula.jpg">
                </div>
            </div>

            <div class="gallery-item">
                <div class="gallery-image">
                    <img src="img/Lapangan.jpg">
                </div>
            </div>

            <div class="gallery-item">
                <div class="gallery-image">
                    <img src="img/Perpustakaan.jpg">
                </div>
            </div>

            <div class="gallery-item">
                <div class="gallery-image">
                    <img src="img/AreaParkir.jpg">
                </div>
            </div>
            <div class="gallery-item">
                <div class="gallery-image">
                    <img src="img/RuangKelas.jpg">
                </div>
            </div>
            <div class="gallery-item">
                <div class="gallery-image">
                    <img src="img/RuangDosen.jpg">
                </div>
            </div>
            <div class="gallery-item">
                <div class="gallery-image">
                    <img src="img/Perpustakaan.jpg">
                </div>
            </div>
            <div class="gallery-item">
                <div class="gallery-image">
                    <img src="img/Masjid.jpg">
                </div>
            </div>


        </div>

    </section>

</div>

<footer>
    © 2026 Universitas Bina Sarana Informatika Pontianak
</footer>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
<script src="https://unpkg.com/leaflet-routing-machine/dist/leaflet-routing-machine.js"></script>

<script>

var map = L.map('map').setView([-0.0263,109.3425],13);

L.tileLayer(
'https://tile.openstreetmap.org/{z}/{x}/{y}.png',
{
attribution:'© OpenStreetMap'
}
).addTo(map);

L.marker([-0.05533500014305941, 109.35817790038794])
.addTo(map)
.bindPopup("UBSI Pontianak");

let routingControl;

async function getCoordinates(place){

const response = await fetch(
`https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(place)}`
);

const data = await response.json();

if(data.length > 0){

return[
parseFloat(data[0].lat),
parseFloat(data[0].lon)
];

}

return null;
}

async function showRoute(){

const start =
document.getElementById("start").value;

const end =
document.getElementById("end").value;

const startCoord =
await getCoordinates(start);

const endCoord =
await getCoordinates(end);

if(!startCoord || !endCoord){

alert("Lokasi tidak ditemukan");
return;
}

if(routingControl){

map.removeControl(routingControl);

}

routingControl = L.Routing.control({
waypoints:[
L.latLng(startCoord[0],startCoord[1]),
L.latLng(endCoord[0],endCoord[1])
],
routeWhileDragging:true
}).addTo(map);

}

</script>

</body>
</html>
