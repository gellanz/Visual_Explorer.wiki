Welcome to the Visual_Explorer wiki!

Conocimientos necesarios para continuar con el proyecto, o la recuperación de Noti Explorer:

- Python 3
- Comandos básicos de Linux (terminal y shell scripting)
- Buen manejo de MySQL
Solicitar manual técnico de Noti Explorer en caso de existir

Conocimientos deseables: 
Estos conocimientos no son requeridos como tal ya que quien continue el proyecto puede considerar a este sistema como una caja negra en su mayoría y en el caso de que suelan haber fallos con el sistema.

- Docker
- Vagrant
- MySQL
- Elasticsearch, Kibana

## Principio de funcionamiento del sistema Visual Explorer:

El objetivo de este proyecto fue contenerizar al sistema Visual Explorer para así poder tener un ambiente de desarrollo cerrado y de fácil recreación, esto para que sin importar el equipo en el que se encuentre, pueda ejecutarse sin problema alguno. 

### Carpeta Vagrant

Vagrant nos permite la automatización de máquinas virtuales, dentro de la carpeta Vagrant, encontramos al archivo Vagrantfile, el cuál nos permite hacer dicha automatización.

Primeramente específicamos el sistema operativo Linux con el que trabajaremos, en este caso, Ubuntu 18.06 Bionic, esto debido a que Elasticsearch y Kibana contarán con compatibilidad por algunos años más con esta versión de Ubuntu, de igual manera podemos asignar CPU's y RAM que se le dedicará a la máquina virtual. 

Despues vienen los puertos de redireccionamiento, los puertos que se ocupen dentro de la máquina virtual, deben de ser redirigidos a puertos físicos, por ejemplo, MySQL está funcionando en el puerdo virtual 3306 y se redirecciona al puerto físico 2200. 

Luego vienen las provisiones, la primera de bootstrap.sh contiene las dependencias a instalar (MySQL, Docker, Python, etc). Solo se ejecuta automaticamente una vez al momento de crear la máquina virtual; la siguiente provisión es del archivo start_ELK.sh, este se ejecutará cada que se encienda la VM, lo que hace es ejecutar los contenedores de docker que tienen a Elasticsearch, Kibana y Beats que permiten el monitoreo del sistema. 

Luego vienen los folders sincronizados, lo que hacen es tomar los folders del repositorio y hacer que sean visibles para la VM, todo cambio hecho ya sea en los archivos de la máquina física o la virtual, se sincronizarán. 

Al último está un trigger, este ejecutará al archivo stop_ELK.sh cada que la VM se detenga, lo que hace es detener los servicios de Docker, si estos no se detuviesen, la VM no puede apagarse.

### Carpeta Scripts

Esta carpeta contiene scripts desarrollados para poder comprobar el funcionamiento y/o creación de varias dependencias del sistema, destacan:
- Los ya mencionados stop_ELK.sh y start_ELK.sh
- es_index_creation.py: lo que hace este script esla creación de indices de Elasticsearch
- testfreeling.pt: checa si la instalación de Freeling fue exitosa
- testMySQL.py: checa si la conexión a la base de datos es exitosa
- boot_db_first_time.sh: si es la primera vez que se crea la máquina virtual, acelera dicho proceso al cambiar parametros de innoDB.

### Carpeta News

Contine los archivos clonados de la página web original usando HTTracker. Primeramente, la página web estaba dentro de una Vagrant VM con solamene Joomla y Apache, por lo que no existían como tal los archivos y no era posible el traslado de la página.

### Docker

Los archivos de creación para los contenedores de Docker son sincronizados usando las bondades de Vagrant antes mencionadas, tenemos a docker-compose.yml, el cual es usado para crear a los contenedores de Elasticsearch, Kibana, Metricbeat y Heartbeat. También tenemos a la carpeta Beats_ELK, la cual contiene archivos que serán copiados a directorios dentro de la VM para que puedan funcionar correctamente.

### Carpeta Automate

Todos los archivos de esta carpeta son autoría de la Maestra Estela Yadira Hernandez Cruz, lo que el presente servidor de servicio social realizo fue principalmente cambiar las credenciales para la basede datos en MySQL y la direción de Elasticsearch dentro de los scripts. Esta carpeta contiene los archivos usados para la automatización del proceso ETL de descarga de noticias del sistema Noti Explorer, procesado de las mismas y carga a Elasticsearch.