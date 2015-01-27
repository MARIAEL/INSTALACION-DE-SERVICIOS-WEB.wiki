OpenSSH (Open Secure Shell) es un conjunto de aplicaciones que permiten realizar comunicaciones cifradas a través de una red, usando el protocolo SSH.  

para instalarlo poner en Ubuntu el siguiente comando:  

sudo apt-get install openssh-server  

Para comprobar que funcione hemos de seguir estos pasos:  

En MV Virtualbox cambiar la conexión NAT a ADAPTADOR PUENTE.  
De este modo tendremos en nuestro Servidor una IP real y no virtual que era la que teníamos.  

![](http://grabilla.com/0511b-3a286a49-8b45-49c9-ae4f-2945c8fd2252.png)

En segundo lugar desde la aplicación PUTTY, que es un emulador de terminal de código abierto que nos da acceso a cualquier servidor por medio de su IP, debemos poner la IP de nuestro servidor, su login y password. Si se conecta es que hemos instalado correctamente Open SSH-server.  

![](http://grabilla.com/0511b-d778b1e0-1d40-44d9-90ca-69ffee2a72d3.png)
