# 
}


@keyframes brillo{

50%{

text-shadow:0 0 25px #e040fb;

}

}




p{

font-size:21px;

color:#5d4037;

line-height:1.6;

}




button{


background:#9c27b0;

color:white;

border:none;

padding:15px 30px;

border-radius:30px;

font-size:18px;

cursor:pointer;


transition:.3s;

}



button:hover{

background:#6a1b9a;

transform:scale(1.1);

}




#extra{


display:none;

animation:aparecer 1s;

}




@keyframes aparecer{


from{

opacity:0;

transform:translateY(20px);

}


to{

opacity:1;

transform:translateY(0);

}


}



/* CORAZONES */


.corazon{


position:absolute;

bottom:-60px;

animation:flotar linear infinite;

z-index:1;

}



@keyframes flotar{


0%{

transform:translateY(0) rotate(0deg);

opacity:1;

}



100%{

transform:translateY(-120vh) rotate(360deg);

opacity:0;

}


}



</style>

</head>



<body>



<div class="carta">


<h1 class="brillo">

Melanii ❤️

</h1>



<p>


Perdóname mi amor 🥺💜


<br><br>


Sé que te lastimé y quiero pedirte perdón de corazón.

Sé que mentirte estuvo mal y entiendo que pude romper tu confianza.


<br><br>


No quiero buscar excusas, quiero aceptar mi error y demostrarte que puedo hacerlo mejor.


<br><br>


Dame otra oportunidad ❤️

Desbloquéame por favor 🥺


<br><br>


Te amo mucho mi morochita hermosa 🤎🤍


</p>




<button onclick="mostrar()">

Tengo algo más que decirte 💌

</button>



<div id="extra">


<p>


Gracias por los momentos hermosos que hemos vivido.


<br><br>


No quiero perderte.

Voy a esforzarme para recuperar tu confianza y demostrarte con hechos lo mucho que te amo ❤️


</p>


<h2>

Siempre tú 💜

</h2>


</div>


</div>





<script>


function mostrar(){


document.getElementById("extra").style.display="block";


}




let colores=[

"💜",

"🤎",

"🤍"

];



for(let i=0;i<70;i++){


let corazon=document.createElement("div");


corazon.className="corazon";


corazon.innerHTML=colores[Math.floor(Math.random()*colores.length)];



corazon.style.left=Math.random()*100+"vw";


corazon.style.animationDuration=(5+Math.random()*8)+"s";


corazon.style.fontSize=(20+Math.random()*40)+"px";



document.body.appendChild(corazon);


}



</script>


</body>

</html>
