# Instalación de Debian 13 — 1.º ASIR

Documentación del ejercicio de instalación de **Debian 13** en máquina virtual (VirtualBox) para el módulo de 1.º de ASIR.

## Requisitos del enunciado (según lo indicado)
- Crear los usuarios indicados (`usuario` y `root`, con la contraseña especificada en el enunciado).
- Configurar al menos tres particiones: `/`, `/home` y Swap (área de intercambio).

## Entorno de pruebas
- **Sistema operativo:** Debian 13
- **Virtualización:** VirtualBox (`SCSI3 (0,0,0) (sda) - 21.5 GB ATA VBOX HARDDISK`)
- **Capturas incluidas en `img/`:**
  - `img/particion.png`
  - `img/eleccion de disco.png`
  - `img/primer disco.png`
  - `img/segundo disco.png`
  - `img/tercer disco.png`
  - `img/creacion de particiones.png`
  - `img/todos los discos creados.png`
  - `img/nuevo usuario.png`
  - `img/poner nombre root.png`

## Descripción del procedimiento

### 1. Configuración de usuario y red (según capturas disponibles)
1. En la pantalla **Configurar usuarios y contraseñas** (`nuevo usuario.png`), se introduce `usuario` en el campo *Nombre completo para el nuevo usuario*.
2. En la pantalla **Configurar la red** (`poner nombre root.png`), se introduce `root` como *Nombre de la máquina*.

![Nuevo usuario](img/nuevo%20usuario.png)
![Nombre de la máquina](img/poner%20nombre%20root.png)

### 2. Particionado del disco
1. En **Particionado de discos** (`particion.png` y `eleccion de disco.png`), se accede al asistente de particionado y a las opciones de tipo de partición / sistema de ficheros.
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
![Creación de particiones](img/creacion%20de%20particiones.png)
![Todos los discos creados](img/todos%20los%20discos%20creados.png)
