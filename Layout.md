#Como realizar los bordes de una página web: la altura y anchura de:
* cabecera
* barra navegación
* menú
* contenido
* pie de página
```html

<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Layout</title>
	<style>
		body{
			background-color:#eee;
			color: #000000;
			font-family: "Trebuchet MS", Arial, "Times New Roman";
			font-size: 1.2em;
		}
		#wrapper{
			background-color:white;
			margin:60px auto;
			width: 900px;
			height:1024px;
	
		}
		
		#header{
			background-color:#901AB2 ;
			height: 120px;
			width: 900px;
		}	
		#navigation{
			background-color: #FFBE25;
			width: 900px;
			height: 50px;
		
		}
		#menu{
			background-color: #C90CFF;
			width: 200px;
			height: 725px;
			float:left;
		}
		#content{
			background-color:#1ECC89;
			width: 900px;
			height:725px;
		}
		#footer{
			background-color:#5FB293;
			width:900px;
			height:150px;
			
		}
			
		
	</style>
</head>
<body>

	<!--contenedor principal: start-->
	<div id="wrapper">
		<!--cabecera: start-->
		<div id="header">
			Cabecera
		</div>
		
		<!--navigation:start-->
		<div id="navigation">
			Navegación
		</div>
		<!--navigation:end-->
		
		<!--Menu:start-->
		<div id="menu">
			Menú
		</div>
		<!--menu:end-->
		
		<!--content:start-->
		<div id="content">
			Contenido
		</div>
		<!--content:end-->
		
		<!--footer:start-->
		<div id="footer">
			Pie de página
		</div>
		<!--footer:end-->
		
	

	
	
	</div>
		<!--Contenedor principal:end-->
	
</body>
</html>

```