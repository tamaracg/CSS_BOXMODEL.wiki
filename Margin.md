#Como hacer margin: 
Margin es la separación que hay entre imagenes, celdas (cajas)...

Ejemplo:
```html

<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	<style>
		p{
			border: 1px solid gray;
			
		}
		#estilo{
			padding: 10px;
		}
		img{
			border: 3px solid red ;
			background-color:green;
			padding: 5px;
			margin: 80px 20px 10px 30px;
		}
	</style>
</head>
<body>
	
	<p id="estilo">Esto es un párrafo</p>
	<p>Esto es un párrafo</p>
	
	<img src="http://www.galifruit.com/wp-content/uploads/2012/03/naranjito-1982.jpg" alt="naranjito">
	<img src="http://www.galifruit.com/wp-content/uploads/2012/03/naranjito-1982.jpg" alt="naranjito">
	<img src="http://www.galifruit.com/wp-content/uploads/2012/03/naranjito-1982.jpg" alt="naranjito">

</body>
</html>

**Tipos de margin:** 
1. margin top.
2. margin right.
3. margin bottom.
4. margin left.
```