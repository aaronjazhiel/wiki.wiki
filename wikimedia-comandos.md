Pasos para levantar un contenedor de wikimedia

Lo importante es el archivo de configuración 

*  mv LocalSettings.php volumenes/

* docker run         --name mysql-wiki        
 -v /home/ubuntu/Users/Anzen/srv/mysql/conf.d:/etc/mysql/conf.d         
 -v /home/ubuntu/Users/Anzen/srv/mysql/initdb.d:/docker-entrypoint-initdb.d         
 -v /home/ubuntu/Users/Anzen/srv/mysql/data:/var/lib/mysql         
 -e MYSQL_ROOT_PASSWORD=anzenroot123 -p 8070:70         -d mysql
