# Instalación de Debian 13 — 1.º ASIR

### 1. Configuración de usuario y red (según capturas disponibles)
1. En la pantalla **Configurar la red** , se introduce `root` como *Nombre de la máquina*.
2. En la pantalla **Configurar usuarios y contraseñas**, se introduce `usuario` en el campo *Nombre completo para el nuevo usuario*.
![Nombre de la máquina](img/poner%20nombre%20root.png)
![Nuevo usuario](img/nuevo%20usuario.png)

### 2. Particionado del disco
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

### 3. Instalación y verificación del servidor SSH
1. Se ejecuta `sudo apt install openssh-server` para instalar el servidor OpenSSH.
2. Se comprueba el estado del servicio mediante `systemctl status ssh`, verificando que `ssh.service` aparece como `active running`, `enabled` y escuchando en el puerto `22`.

![Instalación y estado de SSH](img/instalacionssh.png)

### 4. Usuarios en el sistema
Elegí `cat /etc/passwd` porque muestra todas las entradas de usuario completas sin filtrar, permitiendo ver a la vez `root` y las numerosas cuentas internas o de servicios que crea el sistema.

En la imagen se ve el usuario root 

![Usuarios creados en el sistema](img/usuarios-creados.png)

### 5. Cambio del nombre del host
1. Usamos el comando `hostnamectl set-hostname gonzalo` desde la terminal como `root` para cambiar el nombre.
2. Debemos cerrar el terminal y abrirlo de nuevo y ya tendríamos el nombre de host cambiado.

![Ejecución de hostname gonzalo](img/cambio-nombre.png)
![Nombre de host actualizado en la terminal](img/cambio-nombre-2.png)

# 2. Acceso remoto
### Conexión por SSH
Desde el equipo anfitrión en PowerShell se conecta por SSH a la máquina virtual `ssh usuario@192.168.1.34`, confirmando la huella del servidor y accediendo a la sesión de `usuario` en `gonzalo`.

![Conexión por SSH](img/conectado-ssh.png)

### Crear usuario Heidi
Para crear el usuario heidi desde nuestra maquina anfitriona desde shh usamos el comando `adduser heidi` previamente debemos entrar en root con su - 

![Creación de Heidi](img/creacion-usuario-heidi.png)

### Usuarios conectados
Con el comando `who` miramos los usuarios conectados

![Usuarios conectados](img/usuarios-conectados.png)

### Entrar como Heidi

Para entrar como Heidi debemos salir con `exit` y volvemos a poner `shh heidi@192.168.1.34`y ya estaríamos como heidi

![heidi](img/Heidi.png)

### Terminal
![tty](img/tty.png)

# Características del servidor remoto

### Fecha actual en formato Día-mes-año: 
![fecha](img/date.png)
### Versión de Debian: 
![version](img/version.png)
### Núcleo: 
![nucleo](img/nucleo.png)
### Memoria RAM libre: 
![tty](img/tty.png)
### Tipo de CPU y núcleos: 
![RAM](img/memoria.png)
### Disco duro y capacidad: 
![Disco](img/disco-duro.png)
### Capacidad libre del punto de montaje de / y /home: 
![capacidad](img/capacidad.png)
### Tamaño ocupado de los usuarios que hay /home (usuario y heidi):
![Tamaño](img/du.png)

# Red

### IP: 
![IP](img/ip.png)
### Estática o fija: 
![Estatica](img/estatica.png)
### Puerta de enlace: 
![Puerta](img/puerta.png)
### DNS: 
![DNS](img/dns.png)
### Ping a la puerta de enlace: 
![ping Puerta enlace](img/ping-1.png)
### Ping al 8.8.8.8 
![Ping Google](img/ping-2.png)
### Ping a google.es
![Google](img/ping-3.png)

# Directorios, ficheros y permisos. 

Para ver todos los archivos incluso los ocultos ususamos el comando `ls -la` 
![archivos](img/ls.png)

### Ficheros ocultos de configuración en Bash

* **`.bashrc`**: Se ejecuta automáticamente cada vez que se abre una nueva terminal o *shell* Bash interactiva que no es de inicio de sesión. Su función principal es personalizar el entorno de trabajo diario del usuario, definiendo alias de comandos, colores de la terminal, apariencia del *prompt*, historial, funciones y opciones de autocompletado.

* **`.profile`**: Se carga una única vez al iniciar sesión en el sistema, como al conectarse por SSH o entrar en consola. Se utiliza fundamentalmente para establecer las variables de entorno globales del usuario y preparar su sesión antes de lanzar el entorno gráfico o el intérprete de comandos.

* **`.bash_logout`**: Se ejecuta de forma automática en el momento en que el usuario cierra una *shell* Bash de inicio de sesión mediante `exit`. Permite automatizar tareas de limpieza y privacidad al desconectarse, como borrar la pantalla de la consola o eliminar archivos temporales de la sesión.

### 2. Mensajes de bienvenida y fecha en `~/.bashrc`
Se añadieron al final de `~/.bashrc` las instrucciones `echo` para mostrar el usuario (`$USER`), el nombre del servidor (`$(hostname)`) y la fecha (`$(date +%d-%m-%Y)`).
![bash](img/nombre.png)
### 3. Recarga de la configuración
* **Opción a):** Cerrar la sesión o terminal y volver a loguearse para que Bash lea la configuración al iniciar.
* **Opción b):** Ejecutar `source ~/.bashrc` para aplicar los cambios al instante en la sesión actual sin reiniciar.
![bash](img/bash.png)
### 4. Alias personalizados (`Fecha` y `Limpiar`)
Se añadieron al final de `~/.bashrc` los alias `Fecha` (`date +%d-%m-%Y`) y `Limpiar` (`history -c && clear`), recargando después con `source ~/.bashrc` para comprobar su funcionamiento.
![fecha](img/fecha.png)
### 5. Nuevo inicio de sesión y ficheros ocultos
Tras salir (`exit`) y volver a entrar como `heidi`, al listar con `ls -la` aparecen o se actualizan elementos como `.bash_history`, `.local`, `.bashrc.ORIGINAL` y el propio `.bashrc` modificado.
![bash](img/bash-historial.png)
