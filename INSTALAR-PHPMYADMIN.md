Descargar el programa desde el navegador yendo a la página oficial de Myadmin. 

Copiarlo desde la carpeta de descargas pero primero descomprimirlo.  

Después copiarlo en mi carpeta personal en Filezilla.  

Ir a Ubuntu y poner los siguientes comandos:  

cd /home/USUARIO/phpMyAdmin (enter) para ir a la carpeta donde quiero operar  

Luego el siguiente comando:  
sudo cp -r phpMyAdmin /var/www/html  

Si nos da error instalarlo desde Ubuntu:  

sudo apt-get install phpmyadmin  

Tras preguntar contraseñas nos aparecerá esta pantalla:  

![](http://grabilla.com/0511b-23a1fc8c-db99-4c9d-a8fd-5d5d9148589b.png)

Hay que cambiar el NAT a MODO PUENTE.

Reiniciar la máquina (sudo reboot).

Ejecutar el comando ifconfig para averiguar la IP real de la nueva máquina Ubuntu.  

Luego ir al navegador y poner http://192.168.1.126/phpmyadmin (la IP correspondiente al servidor donde lo hemos instalado).  

Nos pide configurar el idioma.  
    
En usuario poner root y nuestra contraseña.  
 
Crear una base de datos que llamaremos wordpress1 y le indicamos el idioma (UTF8 SPANISH.CI)  
  
A continuación entramos en la nueva base de datos que hemos creado (1wordpress1) y desde privilegios agregamos un usuario (servidor-11) y localhost, informando las contraseñas oportunas.  

Con esto finalizamos la instalación de phpMyAdmin.
