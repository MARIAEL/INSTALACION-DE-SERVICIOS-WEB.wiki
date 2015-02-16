#QUE ES VSFTPD  

Vsftpd (Very Secure FTP Daemon) es un equipamiento lógico utilizado para implementar servidores de archivos a través del protocolo FTP.  
Se distingue principalmente porque sus valores predeterminados son muy seguros y por su sencillez en la configuración.  

#INSTALACIÓN EN UBUNTU SERVER  

Deberemos instalar el paquete: vsftpd en nuestro equipo.  

Si utilizamos Debian, Ubuntu y otras derivadas: 

sudo apt-get install vsftpd

En caso de no encontrarlo, buscad en vuestros repositorios (apt-cache search vsftpfd)y mirad qué paquete debéis instalar.  
  
cd / (para ir a la raiz)  
  
cd /etc (para ir a la carpeta etc y comprobar que está vsftpd.config hacer ls)  

Hacer copia de seguridad de la versión de la intalación:  
   
Desde la carpeta etc poner  

sudo cp vsftpd.conf vsftpd.old (copia de seguridad)  

#Configuración  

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


#Crear usuarios  

Lo que tenemos que hacer ahora es crear el fichero chroot_list que contendrá una lista de los usuarios a enjaular de la siguiente forma:   

usuario1   

usuario2  


Y así todos. Sólo tendremos que crear tantas líneas con usuarios del sistema que vayan a tener acceso al FTP como queramos.   

Expliquemos este punto. Los usuarios del servicio FTP serán los usuarios del sistema. Veamos cómo crear y gestionar los usuarios.  

Ya que tenemos el servicio configurado en sus opciones básicas pasemos a crear los usuarios que accederán al sistema.  
Los usuarios serán por defecto los del sistema pero podemos crear usuarios que no tengan shell asignada para dedicarlos ex professo al uso del FTP.   

Crearemos un usuario y lo asignaremos a /var/www/html que es donde se encuentran los datos web, el usuario se llamará “prueba” y tendrá de contraseña “probando”.   

$ sudo adduser –home /var/www/html –no-create-home –shell /bin/false prueba  

Ahora nos pedirá la contraseña y paso seguido debemos añadir el usuario al grupo del FTP:   

$ sudo addgroup prueba ftp

Repetiremos los mismos pasos, sin olvidarnos de darlos de alta en el fichero para enjaularlos. Con esto ya tendremos listos los usuarios.   

**Inicio del servicio**  

Lo siguiente será iniciar el servicio:   

/etc/init.d/vsftpd start  

En caso de querer reiniciarlo:   

/etc/init.d/vsftpd restart  

Por defecto cuando se instala, aptitude o apt-get hace que este servicio se inicie automaticamente al arrancar el equipo...  
Comento que hay una manera "grafica" de dar de alta o de baja servicios cuando se inicia la PC.   

sudo aptitude install rcconf  

Iniciando este programita, simplemente posicionandonos sobre el servicio y tocando la barra espaciadora podemos hacer que ese servicio en particular arranque o no siempre que iniciamos el sistema, a partir de que lo iniciemos nuevamente una vez hecho el cambio. 