# Instalación de Debian 13 — 1.º ASIR

## 1. Configuración de usuario y red (según capturas disponibles)
1. En la pantalla **Configurar la red** , se introduce `root` como *Nombre de la máquina*.
2. En la pantalla **Configurar usuarios y contraseñas**, se introduce `usuario` en el campo *Nombre completo para el nuevo usuario*.
![Nombre de la máquina](img/poner%20nombre%20root.png)
![Nuevo usuario](img/nuevo%20usuario.png)

## 2. Particionado del disco
1. En **Particionado de discos** , se accede al asistente de particionado y a las opciones de tipo de partición / sistema de ficheros donde elegimos la partición de forma manual.
2. Se configuran tres particiones primarias en el disco `sda`:
  - **Partición #1** (`primer disco.png`): sistema de ficheros `ext4` transaccional montado en `/`.
  - **Partición #2** (`segundo disco.png`): sistema de ficheros `ext4` transaccional montado en `/home`.
  - **Partición #3** (`tercer disco.png`): configurada como `área de intercambio` (`intercambio`).
3. En las capturas de resumen del particionado se muestran las tres particiones primarias (`/` en `ext4`, `/home` en `ext4` e `intercambio`), con los siguientes tamaños registrados en cada captura:
  - En `creacion de particiones.png`: `#1` de `10.0 GB` (`/`), `#2` de `5.0 GB` (`/home`) y `#3` de `6.5 GB` (`intercambio`).
  - En `todos los discos creados.png`: `#1` de `7.0 GB` (`/`), `#2` de `8.0 GB` (`/home`) y `#3` de `6.5 GB` (`intercambio`).

![Particionado](img/particion.png)
![Elección de disco](img/eleccion%20de%20disco.png)
![Partición 1](img/primer%20disco.png)
![Partición 2](img/segundo%20disco.png)
![Partición 3](img/tercer%20disco.png)
![Todos los discos creados](img/todos%20los%20discos%20creados.png)

## 3. Instalación y verificación del servidor SSH
1. Se ejecuta `sudo apt install openssh-server` para instalar el servidor OpenSSH.
2. Se comprueba el estado del servicio mediante `systemctl status ssh`, verificando que `ssh.service` aparece como `active running`, `enabled` y escuchando en el puerto `22`.

![Instalación y estado de SSH](img/instalacionssh.png)

## 4. Usuarios en el sistema
Elegí `cat /etc/passwd` porque muestra todas las entradas de usuario completas sin filtrar, permitiendo ver a la vez `root` y las numerosas cuentas internas o de servicios que crea el sistema.

En la imagen se ve el usuario root 

![Usuarios creados en el sistema](img/usuarios-creados.png)

## 5. Cambio del nombre del host
1. Usamos el comando `hostnamectl set-hostname gonzalo` desde la terminal como `root` para cambiar el nombre.
2. Debemos cerrar el terminal y abrirlo de nuevo y ya tendríamos el nombre de host cambiado.

![Ejecución de hostname gonzalo](img/cambio-nombre.png)
![Nombre de host actualizado en la terminal](img/cambio-nombre-2.png)

# 2. Acceso remoto
## Conexión por SSH
Desde el equipo anfitrión en PowerShell se conecta por SSH a la máquina virtual `ssh usuario@192.168.1.34`, confirmando la huella del servidor y accediendo a la sesión de `usuario` en `gonzalo`.

![Conexión por SSH](img/conectado-ssh.png)

## Crear usuario Heidi
Para crear el usuario heidi desde nuestra maquina anfitriona desde shh usamos el comando `adduser heidi` previamente debemos entrar en root con su - 

![Creación de Heidi](img/creacion-usuario-heidi.png)

## Usuarios conectados
Con el comando `who` miramos los usuarios conectados

![Usuarios conectados](img/usuarios-conectados.png)

## Entrar como Heidi

Para entrar como Heidi debemos salir con `exit` y volvemos a poner `shh heidi@192.168.1.34`y ya estaríamos como heidi

![heidi](img/Heidi.png)

## Terminal
![tty](img/tty.png)

# Características del servidor remoto

## Fecha actual en formato Día-mes-año: 
![fecha](img/date.png)
## Versión de Debian: 
![version](img/version.png)
## Núcleo: 
![nucleo](img/nucleo.png)
## Memoria RAM libre: 
![tty](img/tty.png)
## Tipo de CPU y núcleos: 
![RAM](img/memoria.png)
## Disco duro y capacidad: 
![Disco](img/disco-duro.png)
## Capacidad libre del punto de montaje de / y /home: 
![capacidad](img/capacidad.png)
## Tamaño ocupado de los usuarios que hay /home (usuario y heidi):
![Tamaño](img/du.png)

# Red

## IP: 
![IP](img/ip.png)
## Estática o fija: 
![Estatica](img/estatica.png)
## Puerta de enlace: 
![Puerta](img/puerta.png)
## DNS: 
![DNS](img/dns.png)
## Ping a la puerta de enlace: 
![ping Puerta enlace](img/ping-1.png)
## Ping al 8.8.8.8 
![Ping Google](img/ping-2.png)
## Ping a google.es
![Google](img/ping-3.png)

# Directorios, ficheros y permisos. 

## Para ver todos los archivos incluso los ocultos ususamos el comando `ls -la` 
![archivos](img/ls.png)

### Ficheros ocultos de configuración en Bash

* **`.bashrc`**: Se ejecuta automáticamente cada vez que se abre una nueva terminal o *shell* Bash interactiva que no es de inicio de sesión. Su función principal es personalizar el entorno de trabajo diario del usuario, definiendo alias de comandos, colores de la terminal, apariencia del *prompt*, historial, funciones y opciones de autocompletado.

* **`.profile`**: Se carga una única vez al iniciar sesión en el sistema, como al conectarse por SSH o entrar en consola. Se utiliza fundamentalmente para establecer las variables de entorno globales del usuario y preparar su sesión antes de lanzar el entorno gráfico o el intérprete de comandos.

* **`.bash_logout`**: Se ejecuta de forma automática en el momento en que el usuario cierra una *shell* Bash de inicio de sesión mediante `exit`. Permite automatizar tareas de limpieza y privacidad al desconectarse, como borrar la pantalla de la consola o eliminar archivos temporales de la sesión.

## Hacemos una copia de .bashrc y lo llamamos .bashrc-ORIGINAL con el comando `cp`

![copia](img/copia.png)

## Entramos en .bashrc y en la ultima fila añadimos las 3 lineas de comando para que nos de el mensaje

![bash](img/nombre.png)

## Despues reiniciamos y ponemos el comando `source ~/.bashrc` y nos enseña el mensaje.

![bash](img/bash.png)

## Volvemos a entrar en .bashrc y añadimos al final las dos lineas de comando y se crea la relación

![fecha](img/fecha.png)

## Salimos de heidi y volvemos a entrar para visualizar los nuevos ficheros que se han creado en este caso se ha creado `.bash_history` 

![nuevos](img/ls.png)

## Visualiza el historial: `history`

![histroial](img/historial.png)

## Visualiza lo que hay dentro de fichero .bash_history 

![histroial](img/cat-history.png)


## Mi promt ahora mismo es `heidi@gonzalo` ya que estoy en el usuario heidi dentro del servidor gonzalo

![promt](img/pront.png)

 ## Accede al fichero .bashrc

 ![cap](img/cap.png)

### Estando como root

## Crear baseDatos con `mkdir`
 
 ![mkdir](img/mkdir.png)

 ## Crear crearCopias.sh

  ![SH](img/crear-sh.png)

  ## Permisos

   ![permisoss](img/permisos.png)

   ## copia.sh

   ![SH COPIA](img/copia-sh.png)

   ## Borrar los archivos

   ![BORRAR](img/borrado.png)

   ## Recuperar los archivos

   ![Recuperar](img/recuperación.png)

   # 6. Filtros

   ## Nuestra las 5 primeras y ultimas lineas

   ![5](img/55.png)

   ## Averigua los registros
  
   ![Registros](img/-C.png)

   ## Registros relacionados con errores de conexión SSH.

   ![error](img/error-ssh.png)

   ## Mensajes de error

   ![error](img/sed.png)
   
   ## Combina los archivos nombres.txt y correos.txt 

   ![empleados](img/empleados.png)

   ## Combina los archivos trabajadores.txt y salarios.txt

  ![salarios1](img/trabajadores-salarios1.png)

   ## Muestra únicamente los nombres y salarios de los trabajadores

  ![awk](img/awk.png)

   ## Ordenados por salario

  ![sort](img/sort.png)

   ## Sueldos mayores a 1750€

  ![-F](img/-F.png)

# 8. Instalación y puesta en marcha de un servidor web 

  ## Localiza los archivos de configuración

  ![cat](img/cat-source.png)

  ## Actualiza la información de los paquetes disponibles

  ![update](img/apt-update.png)

   ## Consulta de la descripción del paquete

  ![policia](img/apt-policy.png)

   ## Instalación el servidor web Apache

  ![instalación](img/apt-instal.png)

   ## Localización el archivo HTML 

  ![html](img/html.png)

  ## Prueba del HTML

  ![prueba](img/prueba.png)

  ![prueba](img/prueba-ok.png)

   ## Detención del servicio Apache

   ![system](img/system.png)

   ![fallo](img/fallo.png)

   ![arrancando](img/arrancado.png)
# 9.Despliegue de una página web
  ## Descarga con wget

   ![descarga](img/descarga.png)

  ## Identificación y descompresión

   ![file](img/file.png)

  ## Estructura y localización

   ![lime](img/lime.png)

  ## Despliegue en Apache

   ![Apache](img/cp-r.png)

## Comprobación en navegador

   ![www](img/pagina-web.png)
   
## Modificación de index.html

   ![editado](img/editado.png)


## Paquetes instalados

![paquetes](img/paquetes.png)

## Pequeño script

![script](img/script.png)

## Comprobación

![comprobación](img/comprobación.png)

# 10. Instalación de software desde repositorios externos 

### Instalación

![bro](img/browser.png)

![key](img/key.png)

### Instalación de Brave en Debian y función de cada comando

* `apt install -y curl`: instala `curl` de forma no interactiva para descargar el llavero y el archivo de repositorio.
* `curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg`: descarga y guarda la clave pública de firma de Brave en `/usr/share/keyrings/`.
* `curl -fsSLo /etc/apt/sources.list.d/brave-browser-release.sources https://brave-browser-apt-release.s3.brave.com/brave-browser.sources`: añade el archivo de fuente del repositorio oficial de Brave en `/etc/apt/sources.list.d/`.
* `apt update`: actualiza los índices de paquetes de APT incluyendo el nuevo repositorio.
* `apt install -y brave-browser`: instala el navegador `brave-browser` y sus dependencias.

###  Localiza la clave pública GPG

![bro](img/llave.png)

###  Comprueba desde qué repositorio se ha instalado el paquete

![cap](img/cap4.png)

###  Elimina el repositorio de Brave 

![cap1](img/cap5.png)

### Desinstala Brave eliminando también los archivos de configuración 

![rm](img/rm.png)

###Comprueba si existen dependencias que ya no sean necesarias

![cap2](img/cap7.png)
