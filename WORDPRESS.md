CMS (Content Management System) Son páginas web dedicadas a la gestión de contenidos. 

Wordpress es un gestor de contenidos, uno de varios que existen (blogger,Drupal, Joomla).

Es un gestor que nos permite acceder a la web tanto como usuarios como editores de la información que quede reflejada en esa web.  

Cada vez que tengamos que instalar una nueva web en nuestro servidor hemos de instalar una nueva base de datos en  PhpMyAdmin.  


Vamos a instalar wordpress en PhpMyAdmin, para ello necesitamos tener instalado LAMP. 
 
Buscamos en el navegador DESCARGA WORDPRESS EN ESPAÑOL 
 
Una vez descargado, ir a INICIO--DESCARGAS--WORDPRESS.ZIP  
Descomprimirlo con el comando abrir en WORDPRESS 4.1(botón dr ratón)  
   
Ir a Filezilla y pasar wordpress al servidor Ubuntu.  
Tener la precaución de arrastrar el directorio que no tenga números ni guiones wordpress [-4.1-es]   

Crear una carpeta en cd /var/www/html que llamaremos wp-config.php  
Trasladamos todos los archivos a esta carpeta.  

 
![](http://grabilla.com/0511b-b3fa74b4-ea59-4b13-a0cc-b85c8b1bc395.png)  

Entramos y debemos informar estas casillas para configurarlo.  

![](http://grabilla.com/0511b-0d82bc61-92be-48e3-ae57-11676694cc63.png)


![](http://grabilla.com/0511b-dac1978f-b12b-46a7-9eb0-940fd54a79c1.png)  

Este texto que aparece seleccionado hay que copiarlo en PUTTY porque hemos de crear un archivo para poder escribir las páginas web en el servidor.  

Seguir los pasos siguientes:  
 
Desde Putty seguir esta ruta:  
cd /var/www/html 

Ahora poner este comando:  
sudo nano wp-config.php

Aparecerá esta pantalla donde hemos de pegar el texto seleccionado en la pantalla anterior.  
(Podemos pegarlo en Putty con el botón dr. tras seleccionarlo y copiarlo).  

![](http://grabilla.com/0511b-8b5c0bc9-1843-41bb-90bc-367bacf28553.png)

Grabar y salir.  

![](http://grabilla.com/0511b-0806a041-4f95-44c5-abed-80d9db58e581.png)

Enter.  

![](http://grabilla.com/0511b-cfe61984-4e7f-4fab-8724-3b853ce8042a.png)  

Después de cumplimentar los apartados solicitados pulsar INSTALAR WORDPRESS  

![](http://grabilla.com/0511b-71508e00-78e4-4d5f-a34d-66c95c7567c2.png)
