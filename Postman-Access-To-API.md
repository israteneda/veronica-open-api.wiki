<p align="center">
  <a href="" rel="noopener">
 <img width=200px height=200px src="https://i.imgur.com/S8eaSMh.jpg" alt="Bot logo"></a>
</p>

<h3 align="center">Chulla SRI- POSTMAN ACCESS TO API</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

</div>

---

<p align="center"> 🤖 Notas para interactuar con el api
    <br> 
</p>


## 1. 🧐 Obtención de tokens OAuth2.0
Para generar un token para el usuario admin, por ejemplo, podermos ejecutar el siguiente comando curl:
<pre>
curl -u veronica:veronica -X POST http://localhost:8080/veronica/oauth/token -H "Accept:application/json" -d "username=admin&password=veronica&grant_type=password"
</pre>
 
 Pasos
 <ol>
 
 <li>Open POSTMAN</li>
<li>Click on "import" tab on the upper left side.</li>
<li>Select the Raw Text option and paste your cURL command.</li>
<li>Hit import and you will have the command in your Postman builder!</li>
<li>Click Send to post the command</li>
 </ol>

 <b>OJO : La url debe contener VERONICA despues del 8080</b >

## 2. Utilizar el Access:token

El paso anterior devuelve un access_token, el mismo que sera necesitado para todas las demas peticiones.

lo enviamos dentro de los parametros key.. y adicionalmente el usuario y contraseña de acceso al sistema en la ventana de authorization.

## ✍️ Autores

- [@shoniisra](https://github.com/shoniisra)
- [@israteneda](https://github.com/israteneda)
