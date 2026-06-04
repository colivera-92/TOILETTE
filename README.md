# TOILETTE
ESTADO 
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Estado de Baños</title>

<style>
body{
    font-family:Arial;
    text-align:center;
    margin-top:50px;
}

.banio{
    border:1px solid #ccc;
    padding:20px;
    margin:20px auto;
    width:300px;
    border-radius:10px;
}

.estado{
    font-size:30px;
    margin:15px;
}

button{
    padding:10px 20px;
    font-size:18px;
}
</style>
</head>

<body>

<h1>Estado de los Baños</h1>

<div class="banio">
<h2>Baño 1</h2>
<div id="estado1" class="estado">🟢 LIBRE</div>
<button onclick="cambiar(1)">Cambiar</button>
</div>

<div class="banio">
<h2>Baño 2</h2>
<div id="estado2" class="estado">🟢 LIBRE</div>
<button onclick="cambiar(2)">Cambiar</button>
</div>

<script>
function cambiar(numero){

    const estado=document.getElementById("estado"+numero);

    if(estado.innerHTML.includes("LIBRE")){
        estado.innerHTML="🔴 OCUPADO";
    }else{
        estado.innerHTML="🟢 LIBRE";
    }

}
</script>

</body>
</html>
