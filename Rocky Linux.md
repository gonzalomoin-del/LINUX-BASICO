# Guía de Rocky Linux 9 y Gestión de Paquetes (DNF / RPM)

## ¿Qué es Rocky Linux?

**Rocky Linux** es una distribución GNU/Linux de nivel empresarial, gratuita, de código abierto y mantenida por la comunidad, diseñada para ofrecer **compatibilidad binaria 100 % con Red Hat Enterprise Linux (RHEL)**. Surgió como alternativa comunitaria tras el cambio de rumbo de CentOS hacia CentOS Stream, retomando el espíritu original de ofrecer un sistema estable, predecible y alineado con el ecosistema RHEL.

### Características principales
- **Estabilidad y ciclo de vida prolongado:** Cada versión principal cuenta con un soporte extendido (incluyendo actualizaciones de seguridad y correcciones), lo que la convierte en una opción muy habitual tanto en servidores corporativos como en entornos de laboratorio y administración de sistemas.
- **Arquitectura de paquetes `.rpm`:** Utiliza **DNF** (*Dandified YUM*) como gestor de paquetes de alto nivel (encargado de resolver dependencias, gestionar repositorios y calcular transacciones) y **RPM** (*RPM Package Manager*) como herramienta de bajo nivel para consultar, instalar o verificar paquetes `.rpm`.
- **Instalación Minimal (sin interfaz gráfica):** Al instalar mediante la ISO `Minimal` y elegir *Minimal Install*, el sistema arranca directamente en modo texto (TTY/consola) sin entorno gráfico (`GNOME`, etc.), evitando cargas innecesarias de memoria RAM, disco y servicios gráficos.
- **Repositorios oficiales:** Organiza su catálogo en repositorios clave como **BaseOS** (componentes base del sistema operativo) y **AppStream** (aplicaciones, herramientas y lenguajes adicionales).

### Equivalencia rápida con Debian
| Instalar paquete | `apt install <paquete>` | `dnf install <paquete>` |
| Eliminar paquete | `apt remove <paquete>` | `dnf remove <paquete>` |

---

# Comandos de instalación y eliminación en Rocky Linux 9

## 1. Instalar paquetes (`nano`, `wget`)

- **`nano`:** Editor de texto sencillo en consola.
- **`wget`:** Utilidad de línea de comandos para descargar archivos desde URLs.
- **`tree`:** Herramienta para mostrar la estructura de carpetas en forma de árbol.

### Instalación individual

Instalar nano con `dnf install -y nano`

![Nano](img/instalacion-nano.png)

![Nano](img/nano.png)

![Nano](img/instalacion-wget.png)

![Nano](img/wget.png)

Eliminar nano con `dnf remove`

![Nano](img/eliminar-nano.png)
