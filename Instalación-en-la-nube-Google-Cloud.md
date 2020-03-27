![google-compute-engine](uploads/ce0cb854aeb6b40c6e3250716ecee93e/google-compute-engine.png)

[Artículo](https://searchdatacenter.techtarget.com/es/consejo/Cuales-son-las-diferencias-entre-los-archivos-EAR-JAR-y-WAR) para tomar en cuenta que extensión de empaquetado de Java se debería utilizar para desplegar una aplicación a producción.

Pra desplegar la aplicación se utilizó Google Compute Engine que genera una instancia de un sistema operativo, esta instancia puede ser debia, ubuntu u otro sistema linux. Se utilizó el tipo de máquina `n1-standard-1 (1 vCPU, 3,75 GB de memoria)` con Ubuntu 16.04.

Una vez creada la instancia se procede a conectarse mediante ssh

![ssh](uploads/cd4a81d1579ee42f91aecbc0b6037124/ssh.PNG)

Hay que setear una clave al usario roo para lo cuál utilizamos el siguiente comando:

`sudo passwd`

Debemos instalar el software requerido para levantar verónica para esto instalamos postgresql-11 con el siguiente link de [apoyo](https://websiteforstudents.com/how-to-install-postgresql-11-on-ubuntu-16-04-18-04-servers/)

Instalamos Java 8 con el sigueinte [link](https://tecadmin.net/install-oracle-java-8-ubuntu-via-ppa/)

Debemos subir el archivo de veronica.sql al servidor para lo cual damos click en la parte superior derecha de la ventana del navegador de ssh de google y presionamos en el icono de la rueda, damos click en donde dice subir archivo subimos el archivo y por defecto se almacena en el home del usuario, este archivo debemos copiarlo a en una nueva carpeta en el archivo de la instalación de postgres 11.

Con el usuario postgres creamos la base de datos veronica y ejecutamos el script veronica sql en la base mecnionada.

Cambiamos el archivo posrtgres.conf en el main de la carpeta 11 de la instalación de postgres.

Reiniciamos el servicio de postgres con el siguiente comando:
`sudo systemctl restart postgresql.service`

Subimos e archivo .jar generado de verónica con el siguiente comando para que corra en background:

```
#!/bin/sh
nohup java -jar /web/server.jar &
```

Con el comando grep podemos buscar nuestro poceso corriendo:
```
ps -ef | grep java
```
Con el comando `kill` matamos el proceso:
```
kill -9 {PID del proceso} 
```
Con el comando `tail` podemos ver logs:
```
tail -f nohup.out
```

Hay que crear una regla de cortafuegos en la opción de Red de VPC en nuestro proyecto para habilitar el puerto 8080

