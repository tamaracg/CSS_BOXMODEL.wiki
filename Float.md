**Float sirve para mover las cajas flotantes de un lugar a otro de manera que pueden quedar:**

* verticales
* horizontales
* alternadas(dependiendo del tamaño de la caja y del margen en cuestión.
```html

<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	<style>
		body{
			background-color:black;}
			#container{
				width:900px;
				height:1024px;
				background-color:white;
				margin: 10px auto;
				padding:5px;
				border:1px;
				
				
			}
			#izquierda{
				width:268px;
				height:268px;
				background-color:red;
				margin:10px;
				padding:5px;
				border:1px;
				float:left;
			}
			#centro{
				width:268px;
				height:268px;
				background-color:blue;
				margin:10px;
				padding:5px;
				border:1px;
				float:left;
			}
			#derecha{
				width:268px;
				height:268px;
				margin:10px;
				padding:5px;
				border:1px;
				background-color:green;
				float:left;
				
			}
	</style>
</head>
<body>
	<div id="container">
			<div id="izquierda" >rojo</div>
			<div id="centro">azul</div>
			<div id="derecha">verde</div>
	</div>
	
</body>
</html>
```
De esta manera, nos quedaría así:

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	<style>
		body{
			background-color:black;}
			#container{
				width:900px;
				height:1024px;
				background-color:white;
				margin: 10px auto;
				padding:5px;
				border:1px;
				
				
			}
			#izquierda{
				width:268px;
				height:268px;
				background-color:red;
				margin:10px;
				padding:5px;
				border:1px;
				float:left;
			}
			#centro{
				width:268px;
				height:268px;
				background-color:blue;
				margin:10px;
				padding:5px;
				border:1px;
				float:left;
			}
			#derecha{
				width:268px;
				height:268px;
				margin:10px;
				padding:5px;
				border:1px;
				background-color:green;
				float:left;
				
			}
	</style>
</head>
<body>
	<div id="container">
			<div id="izquierda" >rojo</div>
			<div id="centro">azul</div>
			<div id="derecha">verde</div>
	</div>
	
</body>
</html>