# Para crear padding
El padding es el fondo de la caja, el aire que hay en la caja.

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
	
	</style>
</head>
<body>
	
	<p id="estilo">Esto es un párrafo</p>
	<p>Esto es un párrafo</p>

</body>
</html>
```
**O bien tambien podemos simplificarlo con:** 
```html

padding: {10px 20px 5px 5px;}


**Para dar los distintas anchuras o sangrías pueden ser:**
* 1- padding top.
* 2- padding right.
* 3- padding left.
* 4. padding bottom.