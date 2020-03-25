<p align="center">
  <a href="" rel="noopener">
 <img width=200px height=200px src="https://i.imgur.com/FxL5qM0.jpg" alt="Bot logo"></a>
</p>

<h3 align="center">Chulla SRI</h3>

<div align="center">

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

</div>

---

<p align="center"> 🤖 Notas para la instacion de Postgresql
    <br> 
</p>


## 1.a 🧐 Acceder a Bash de Postgresql y crear Base de datos

<pre>
$ sudo -u postgres psql
# CREATE DATABASE "veronica";
\q
</pre>

## 1.b Configurar usuarios de Postgresql para tener acceso a la Base de datos

<pre>
$ sudo -u postgres psql
# GRANT CONNECT ON DATABASE VERONICA TO yourusername;
\q
</pre>

OJO: Solo En caso de ser necesario la contraseña de un usuario se configura con el sig comando

<pre>
$ sudo -u postgres psql
# alter user postgres with password 'passwd';
\q
</pre>

## 2. 🎥 Ejecutar Script "veronica.sql" para creacion de tablas

Existen dos maneras, la primera (detallada en el readme del proyecto)
<pre>
$ cd veronica-open-api/src/sql
$ psql -U postgres veronica < veronica.sql
</pre>

la segunda manera consiste en entrar al bash de postgres y desde alli ejecutar el archivo
<pre>
$ sudo -u postgres psql
# \i path_to_sql_file
\q
</pre>


## 3. 💭 Modificar postgresql.conf
Agregar la siguiente entrada al final del archivo postgresql.conf y reiniciar el servidor de base de datos 
<br>(en mi caso en /etc/postgresql/9.1/main/postgresql.conf)
<pre>
encrypt.key = 8qxBjzCdQkwdpu
</pre>
    

## 4. 💭 Modificar las credenciales de la base de datos
Para la instalación recordar cambiar el nombre de la contraseña en `/veronica/src/filters`
<pre>
filter.jdbc.username=postgres
<b>filter.jdbc.password=psqladmin</b>
</pre>



## 5. 🎈 Instalar Veronica
<pre>
$ cd veronica-open-api
<b>$ mvn clean package install</b>
</pre>

Veronica proporciona dos perfiles de despliegue: Desarrollo y Producción. Cada uno de estos perfiles posee un archivo de configuración situado en /veronica/src/filters. Para desplegar el proyecto con el perfil adecuado, indicar el ambiente como argumento de ejecución.

```
Desarrollo
```
<pre>
$ cd veronica-open-api/app
$ mvn spring-boot:run -Pdevelopment
</pre>


```
Produccion
```
<pre>
$ cd veronica-open-api/app
$ mvn spring-boot:run -Pproduction
</pre>



## ✍️ Autores

- [@shoniisra](https://github.com/shoniisra)
- [@israteneda](https://github.com/israteneda)

