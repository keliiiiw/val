<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Happy Valentine Mowy</title>

<style>

body{
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
font-family:'Segoe UI', cursive;
background: linear-gradient(135deg,#ffb6d9,#ffc0cb,#ffe4ec);
overflow:hidden;
}

/* container */

.container{
text-align:center;
background: rgba(255,255,255,0.15);
padding:40px;
border-radius:25px;
backdrop-filter: blur(10px);
box-shadow: 0 0 30px rgba(255,105,180,0.4);
z-index:10;
}

/* heart utama */

.heart-main{
font-size:110px;
animation: beat 1.2s infinite;
text-shadow:0 0 25px #ff4da6;
}

@keyframes beat{
0%{transform:scale(1);}
50%{transform:scale(1.2);}
100%{transform:scale(1);}
}

h1{
color:white;
letter-spacing:4px;
margin-bottom:25px;
text-shadow:0 0 15px #ff4da6;
}

/* tombol */

button{
padding:12px 35px;
font-size:18px;
border:none;
border-radius:30px;
background:#ff4da6;
color:white;
cursor:pointer;
box-shadow:0 0 20px #ff4da6;
transition:0.3s;
}

button:hover{
transform:scale(1.1);
background:#ff1a8c;
}

/* pesan */

.message{
display:none;
margin-top:30px;
font-size:20px;
color:white;
line-height:1.6;
animation: fade 2s;
}

@keyframes fade{
from{opacity:0;}
to{opacity:1;}
}

/* love jatuh */

.falling{
position:absolute;
top:-10px;
color:#ff4da6;
font-size:20px;
animation: fall linear infinite;
}

@keyframes fall{

to{
transform: translateY(110vh);
opacity:0;
}

}

</style>
</head>

<body>

<div class="container">

<div class="heart-main">❤</div>

<h1>HAPPY VALENTINE MOWY</h1>

<button onclick="showMessage()">NEXT</button>

<div class="message" id="pesan">

Happy Valentine cantik,<br><br>

maaf kalo ini simple banget,<br>
tapi intinya aku sayang banget sama kamu,<br><br>

i love u Chelsea Morenofa ❤️

</div>

</div>

<script>

/* tombol */

function showMessage(){

document.getElementById("pesan").style.display="block";

}

/* love jatuh */

function createLove(){

const love = document.createElement("div");

love.classList.add("falling");

love.innerHTML="❤";

love.style.left=Math.random()*100+"vw";

love.style.animationDuration=(Math.random()*3+2)+"s";

love.style.fontSize=(Math.random()*20+15)+"px";

document.body.appendChild(love);

setTimeout(()=>{
love.remove();
},5000);

}

setInterval(createLove,300);

</script>

</body>
</html>
