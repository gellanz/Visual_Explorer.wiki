Welcome to the Visual_Explorer wiki!
Conocimientos necesarios para continuar con el proyecto:
- Python 3
- Comandos básicos de Linux (terminal y shell scripting)
- Comandos básicos de SQL
Conocimientos deseables: 
- Docker
- Vagrant
- MySQL
- Elasticsearch, Kibana
## Principio de funcionamiento del sistema Visual Explorer:
El objetivo de este proyecto fue contenerizar al sistema Visual Explorer para así poder tener un ambiente de desarrollo cerrado y de fácil recreación, esto para que sin importar el equipo en el que se encuentre, pueda ejecutarse sin problema alguno. 

Funciona de la siguiente manera:
1.- Vagrant nos permite la automatización de máquinas virtuales, dentro del archivo Vagrantfile nosotros específicamos el sistema operativo Linux con el que trabajaremos, en este caso, Ubuntu 18.06 Bionic, esto debido a que Elasticsearch y Kibana contarán con compatibilidad por algunos años más con esta versión de Ubuntu, de igual manera podemos asignar CPU's y RAM que se le dedicará a la máquina virtual. 

Despues vienen los puertos de redireccionamiento, los puertos que se ocupen dentro de la máquina virtual, deben de ser redirigidos a puertos físicos, por ejemplo, MySQL está funcionando en el puerdo virtual 3306 y se redirecciona al puerto físico 2200. 

Luego vienen las provisiones, la primera de bootstrap.sh contiene las dependencias a instalar, solo se ejecuta automaticamente una vez al momento de crear la máquina virtual; la siguiente provisión es del archivo start_ELK.sh, este se ejecutará cada que se encienda la VM, lo que hace es ejecutar los contenedores de docker que tienen a Elasticsearch, Kibana y Beats que permiten el monitoreo del sistema. 

Luego vienen los folders sincronizados, lo que hacen es tomar los folders del repositorio y hacer que sean visibles para la VM, todo cambio hecho ya sea en los archivos de la máquina física o la virtual, se sincronizarán. 

Al último está un trigger, este ejecutará al archivo stop_ELK.sh cada que la VM se detenga, lo que hace es detener los servicios de Docker, si estos no se detuviesen, la VM no puede apagarse.
