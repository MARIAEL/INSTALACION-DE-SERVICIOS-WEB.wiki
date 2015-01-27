$ sudo apt-get install vsftpd  
cd / (para ir a la raiz)  
cd /etc (para ir a la carpeta etc y comprobar que está vsftpd.config hacer ls)  

Hacer copia de seguridad de la versión de la intalación:    
Desde la carpeta etc poner  

$ sudo cp vsftpd.conf vsftpd.old (copia de seguridad)  


A continuación hemos de editar vsftpd.conf para cambiar las siguientes lineas:  

sudo nano vsftpd.conf 

 desconectar usuario  anónimo  
**anonymous_user=NO**  
 los usuarios pueden escribir  
**write_enable=YES**  
 los usuarios solo ven su carpeta  
**local_umask=022**   
 solo accede a su carpeta personal  
**chroot_local_user=NO**  
 permiso para conectar a los usuarios locales  
**local_enable=YES**  

![](http://grabilla.com/0511b-42250c7a-626d-4ada-b741-fde3100711fe.png)  

Grabar los cambios y salir.  
Reiniciar el servidor  

sudo service vsftp restart  

![](http://grabilla.com/0511b-0cb15b9f-94d0-44b6-a5a4-bac5d61aa817.png)  

