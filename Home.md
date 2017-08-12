# VERIFICANDO LA INSTANCIA DE AWS

`* sudo lsb_release -a`

`* sudo dmidecode --type memory`

# INSTALACIÓN DE DOCKER

`* sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D`

`* sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main'`

`* sudo apt-get update`

`* sudo apt-get -y install docker-engine`

`* sudo systemctl status docker`


`* sudo usermod -aG docker $(whoami)`

`* reiniciar `

`* init 6`

`* sudo curl -o /usr/local/bin/docker-compose -L "https://github.com/docker/compose/releases/download/1.8.1/docker-compose-$(uname -s)-$(uname -m)"`


`* sudo chmod +x /usr/local/bin/docker-compose`

`* docker-compose -v `


# INSTALACIÓN DE GIT

`* sudo add-apt-repository "deb http://ppa.launchpad.net/natecarlson/maven3/ubuntu precise main"`

`* sudo apt-get update`

`* sudo apt-get install maven3`

`* /home/usuario`

`* gedit .bashrc`

`* export M2_HOME=/usr/share/maven3`

`* export PATH=$M2_HOME/bin:$PATH`

`* CLASSPATH    /usr/lib/jvm/jdk1.7.0_17/jre`

`* JAVA_HOME    /usr/lib/jvm/jdk1.7.0_17`

`* M2           %M2_HOME%/bin`

`* M2_HOME      /usr/local/apache-maven-3.0.5`

`* Path         ...:/usr/local/apache-maven-3.0.5/bin: ...`

# INSTALACIÓN DE JAVA

`* sudo add-apt-repository ppa:webupd8team/java`

`* sudo apt-get update`

`* sudo apt-get install oracle-java8-installer`

# INSTALACIÓN DE MAVEN

`* sudo add-apt-repository "deb http://ppa.launchpad.net/natecarlson/maven3/ubuntu precise main"`

`* sudo apt-get update`

`* sudo apt-get install maven3`

`* /home/usuario`

`* gedit .bashrc`

`* export M2_HOME=/usr/share/maven3`

`* export PATH=$M2_HOME/bin:$PATH`

`* CLASSPATH    /usr/lib/jvm/jdk1.7.0_17/jre`

`* JAVA_HOME    /usr/lib/jvm/jdk1.7.0_17`

`* M2           %M2_HOME%/bin`

`* M2_HOME      /usr/local/apache-maven-3.0.5`

`* Path         ...:/usr/local/apache-maven-3.0.5/bin: ...`


# INSTALACIÓN DEL ESCRITORIO REMOTO 

`* sudo apt-get update`

`* sudo apt-get install ubuntu-desktop`

`* sudo apt-get install vnc4server`

`* http://www.gatogeek.co/aws-conectarse-una-instancia-ec2-desde-windows-o-linux/`

`* https://www.cristiantala.cl/conectar-a-ec2-a-traves-de-filezilla/`

# RESTAURAR LA BASE DE DATOS DE MONGO DB

`* contexto csb`

`* usuario : 2938674`

`* password: ocho caracteres`

`* capcha concha de mar....`

`* docker ps -a  (muestra contenedores arriba y abajo)`

`* docker exec -it b72df2c55536 bash`

`* entras al contenedor de mongo`

`* docker ps -a `

`* docker exec -it a038953819e2 bash`

`* cd /usr/local`

`* mongorestore mongobackup/`


`* docker-compose up -d`

http://4.193.3.28/csb/


Debemos de colocar este json en esa parte

db.getCollection('banks').find({})

{
    "_id" : 4.0,
    "name" : "multiva",
    "userSessionTimeout" : 600.0,
    "routingKey" : "multivaTranslator"
}

# INSTALACION DE GRADLE

`* Glade busqueda`

`* Buildship`

`* instalar http://download.eclipse.org/releases/neon`

`* JWT`

# Comando de mongo db y redis

` *verifica el estado de mongo sudo systemctl status redis`

`*para mongo service mongod stop`

`*revisar si el servicio esta arriba netstat -plut`

` * configuración  nano /etc/mongod.conf`


`para ver en donde esta escuchando netstat -nlpt | grep 6379`


`comando para verificar que pid esta usando el puerto fuser -n tcp 3000`

`Que servicio esta usando ese proceso $ ps x | grep 7425`.

WIKY PARA SABER PERFOMAR
https://alexecollins.com/spring-boot-performance/


https://www.paradigmadigital.com/dev/microservicios-spring-boot-14-introduccion/?utm_source=Site&utm_campaign=Related_Posts_Right&utm_medium=Blog

https://leakforums.net/thread-819283?tid=819283&&pq=1




 ` cd /etc/modprobe.d/`
  `ls`
  `sudo nano list.conf debemos de poner  el siguiente texto  blacklist ideapad-laptop`
  `init 6 `


https://docs.google.com/spreadsheets/d/1USjv9fNW2d3EUrg2H5iG1XXiOwoPg0TF7aliUEjsaW8/edit#gid=180824860


conEmut 
chocolatey

babun
task warrior
haroopad

launchy

http://pingendo.com/


netstat -anp | grep [no del puerto]
Si el puerto esta ocupado tendremos una salida así:
(Not all processes could be identified, non-owned process info will not be shown, you would have to be root to see it all.)
tcp 0 0 :::11925 :::* LISTEN 17567/java
La última línea indica el número de proceso. En ese caso podemos hacer
ps aux | grep 17567


U= user01
P= TfbXOjMq4
 
U=user02
P= cg3pY6Okj
 
U=user03
P= q83307VqB
 
U=user04
P= MH5XFhOEo
 
U=user05
P= uMnXa6IJ5


USUARIOS              CONTRASEÑAS
QAPRUCOM          SCr4a5i3---usuario mas amplio de controversias
QAPRUTEC          x3qEHq9B ---usuario de compañia
pbasipac          L0sC4b0s ---admin amis, alta de usuarios, fechas

192.10.10.190 (puerto 5000) 
Usuario:     sipac_read
Password:  s1p4cl30

la installation driver es /home/ubuntu/wso2dss-3.5.1/repository/components/lib






