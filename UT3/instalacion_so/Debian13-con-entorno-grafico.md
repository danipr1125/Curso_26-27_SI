# P04 - Instalación de Debian con un entorno gráfico

@autor:Isaías fl 

## Parte A - Ficha de planificación

Configuración que fui eligiendo.

| Pregunta | Tu decisión | Justificación |
|---|---|---|
| Distribución y versión | Debian 13 | Distribución indicada en la práctica. |
| Firmware y tabla de particiones | Arranque BIOS y particiones primarias. | Configuración disponible en la VM. La práctica solicitaba OVMF y GPT. |
| vCPU / RAM / disco | Disco de 24 GiB, unos 25,8 GB. | Recursos disponibles en la máquina utilizada. |
| Esquema de particiones | /boot de 1 GB, / de 15 GB, /var de 5 GB y /home de 4,8 GB. Todas ext4. | Separar el sistema y los archivos. Elegí los tamaños con ayuda de la IA. |
| Nombre del equipo | web02 | Para reconocer la VM. |
| Contraseña de root (sí o vacía) | Dejarla vacía | Para trabajar en el sistema con sudo. |
| Software a instalar | Entorno de escritorio Debian, GNOME, servidor SSH y utilidades estándar. | Software elegido para esta instalación. |

## Parte B - Crear la VM

Estos son los valores que pedía el enunciado.

| Pestaña | Valor |
|---|---|
| General | Nombre `inst-TUUSUARIO`, tu pool |
| SO | ISO `debian-13.x-amd64-netinst.iso`, tipo Linux |
| Sistema | Máquina `q35`, BIOS OVMF, disco EFI en `local-lvm`, sin claves preinscritas si el profesor lo indica, controlador VirtIO SCSI single y QEMU Agent |
| Discos | SCSI, 16 GB, Discard |
| CPU | 2 núcleos, tipo `host` |
| Memoria | 2048 MB |
| Red | `vmbr0`, VirtIO |

### Resumen de creación

Instalé Debian 13 en la segunda VM, con unos 25 GB de disco. Le puse web02 y elegí GNOME para tener escritorio gráfico.

## Parte C - Instalación

| Fase | Opción elegida |
|---|---|
| Menú inicial | Graphical install |
| Idioma / país / teclado | Español / España / Español |
| Red | Configuración automática. Después se activó ens18 desde GNOME. |
| Nombre / dominio | web02 / dominio vacío |
| Root / usuario | Root sin contraseña para trabajar con sudo. Usuario daniel. |
| Particionado | Manual, cuatro particiones ext4. Se continuó sin swap. |
| Réplica | deb.debian.org, sin proxy |
| tasksel | Entorno de escritorio Debian, GNOME, servidor SSH y utilidades estándar. |
| GRUB | Instalado en /dev/sda |

### Inicio, red y usuario

Arranqué la ISO y elegí Graphical install. Puse español, España y teclado español. Dejé que la red se configurara automáticamente. Después puse web02 como nombre del equipo y dejé el dominio vacío.

Dejé root sin contraseña para trabajar con sudo y creé mi usuario daniel. La contraseña del usuario es la que uso para entrar y para ejecutar sudo.

![Nombre del equipo](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2863%29.png)

Aquí puse web02 para reconocer la máquina.

### Disco y particiones

Elegí el particionado manual y revisé que estaba usando el disco virtual de esta máquina. Este paso es delicado porque al confirmar el formateo se borra lo que hubiera en ese disco. Separé /boot, /, /var y /home.

| Partición | Tamaño aproximado | Tipo | Punto de montaje |
|---|---|---|---|
| /dev/sda1 | 1 GB | Primaria, ext4 | /boot |
| /dev/sda2 | 15 GB | Primaria, ext4 | / |
| /dev/sda3 | 5 GB | Primaria, ext4 | /var |
| /dev/sda4 | 4,8 GB | Primaria, ext4 | /home |

![Resumen del particionado](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2877%29.png)

Aquí se ven las cuatro particiones antes de guardar los cambios.

### Paquetes y selección de software

Elegí deb.debian.org como réplica y dejé el proxy vacío.

![Réplica de Debian](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2884%29.png)

Elegí esta réplica para descargar los paquetes de Debian.

En la instalación que muestran mis capturas marqué GNOME, servidor SSH y utilidades estándar. El nuevo enunciado pide XFCE para esta máquina.

Marcar servidor SSH en esta pantalla instala sshd durante la instalación. Si se deja desmarcado, el servidor SSH podría faltar al terminar.

![Selección anterior de software](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2889%29.png)

Esta captura es de la instalación anterior con GNOME.

### Arranque y final de la instalación

Instalé GRUB en /dev/sda, el disco virtual. Si se elige otro disco o se omite el cargador, el sistema puede fallar al arrancar.

![Instalación del cargador de arranque](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2890%29.png)

Aquí se ve el paso de instalación de GRUB.

![Instalación completada](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2893%29.png)

Aquí terminó la instalación y pude reiniciar la máquina.

![Primer arranque de Debian](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2896%29.png)

Aquí aparece el inicio de sesión gráfico.



### Qué tuve que revisar con más cuidado

Tuve que fijarme en el disco antes de formatear, porque elegir otro borraría sus datos. También comprobé que la tarjeta de red tuviera una IP y una ruta de salida. Sin conexión fallaba la descarga de paquetes y tampoco podría conectar las dos máquinas por SSH.

En la selección de programas revisé el servidor SSH y las utilidades estándar. El enunciado de esta entrega pide XFCE. Mis capturas de la instalación anterior muestran GNOME, por lo que tengo que revisar el escritorio para ajustar esta parte. El servidor SSH se instala en esa pantalla durante la instalación.

## Parte D - Comprobaciones posteriores

Estos son los comandos de comprobación y sus capturas.

### Identidad del equipo

hostnamectl

![Identidad del equipo de web02](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2839%29.png)

Aquí comprobé el nombre del equipo y la versión de Debian.

### Distribución y versión

cat /etc/os-release

![Distribución y versión de web02](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2840%29.png)

Aquí se ve que instalé Debian 13.

### Versión del núcleo

uname -r

![Versión del núcleo de web02](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2841%29.png)

Con esta orden comprobé la versión del núcleo.

### Particiones y sistemas de archivos

lsblk -f

![Particiones y montajes de web02](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2842%29.png)

Aquí revisé las particiones y dónde se montan.

### Espacio de la partición raíz

df -h /

![Espacio de la partición raíz de web02](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2843%29.png)

Aquí comprobé el espacio que ocupa el sistema.

### Montajes configurados

cat /etc/fstab

![Contenido de fstab en web02](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2844%29.png)

En este archivo aparecen los UUID y los puntos de montaje.

### Interfaces y direcciones IP

ip -br addr

![Dirección IP y ruta de ens18 en web02](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2855%29.png)

Aquí comprobé la dirección IP de la máquina.

### Tabla de rutas

ip route

La salida aparece en la captura anterior, junto a las direcciones IP.

### Permisos de sudo

sudo -l

![Permisos sudo del usuario daniel](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2846%29.png)

Aquí comprobé que mi usuario puede usar sudo.

### Estado del servicio SSH

systemctl is-active ssh

![Servicio SSH activo](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2847%29.png)

La salida active muestra que el servicio SSH está funcionando.

### Resultados observados

Pude entrar al escritorio con daniel y usar sudo. Al principio no tenía conexión. Activé ens18 desde el menú de red y después apareció la IP 172.20.1.251. Lo comprobé con ip -br addr e ip route. He añadido algunas capturas de las comprobaciones.

### Agente de Proxmox

La práctica pide instalar y activar el agente con estas órdenes.

sudo apt update && sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent

Al actualizar salió un error del DVD. Edité /etc/apt/sources.list y puse # delante de deb cdrom:. Después repetí la orden y pude continuar.

El agente quedó instalado, pero al iniciarlo salió un error. Con ls /dev/virtio-ports/ comprobé que faltaba el directorio.

![Error al iniciar QEMU Guest Agent](../IMG/entornoGr%C3%A1fico/ImagenCEG%20%2860%29.png)

Aquí se ve el error que me salió al iniciar el agente de Proxmox.

## Comprobación final de SSH

Abrí la terminal de web02 y comprobé su dirección con ip -br a.

![Dirección actual de web02](../IMG/entornoGr%C3%A1fico/Imagen_sshCEG%281%29.png)

Aquí ens18 tiene la IP 172.20.1.250.

Después ejecuté sudo systemctl status ssh.

![Estado completo del servicio SSH en web02](../IMG/entornoGr%C3%A1fico/Imagen_sshCEG%282%29.png)

Aquí se ve que SSH está activo, habilitado y escuchando en el puerto 22.

Estas líneas aparecen en la salida de mi terminal.

ssh.service - OpenBSD Secure Shell server  
Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)  
Active: active (running) since Wed 2026-12-16 12:01:03 CET  
Main PID: 728 (sshd)

### Clave SSH y conexión entre las máquinas

La entrega pide crear la clave en esta máquina gráfica y usarla para entrar en web01. Las capturas que tengo muestran que hice la clave en web01. Además, escribí 127.20.1.250 al copiarla, que es una dirección de bucle local. Tengo que repetir esta parte desde web02 hacia la IP de web01.

Las órdenes para esa prueba desde web02 son las siguientes.

ssh-keygen -t ed25519

ssh-copy-id daniel@172.20.1.254

ssh daniel@172.20.1.254

Antes de aceptar la huella comprobaré que la dirección corresponde a web01. Solo se copia la clave pública. La clave privada se queda en la máquina donde la creo.

### Salida real de la conexión de web02 a web01

## Parte E - Preguntas

### 1. ¿Cuántas particiones ha creado el instalador?

Se crearon manualmente cuatro particiones.

| Partición | Tamaño aproximado | Tipo | Punto de montaje |
|---|---|---|---|
| /dev/sda1 | 1 GB | Primaria, ext4 | /boot |
| /dev/sda2 | 15 GB | Primaria, ext4 | / |
| /dev/sda3 | 5 GB | Primaria, ext4 | /var |
| /dev/sda4 | 4,8 GB | Primaria, ext4 | /home |

### 2. ¿Qué identificador usa `/etc/fstab` para cada partición y por qué?

En mi /etc/fstab aparecen UUID para identificar las particiones. Así se pueden reconocer aunque cambie el nombre del disco.

### 3. ¿Qué habría pasado si hubieras puesto contraseña a root? ¿Cómo darías sudo después a tu usuario?

Podría entrar como root con su contraseña. Para dar sudo a mi usuario, entraría como root, instalaría sudo y añadiría daniel al grupo.

su -
apt install sudo
usermod -aG sudo daniel

Después hay que cerrar la sesión del usuario y volver a entrar.

### 4. ¿Cuánto ha tardado la instalación?

Compáralo después con el clon de la P07.

| Proceso | Tiempo |
|---|---|
| Instalación P04 | |
| Clon P07 | |

## Uso de IA

Pregunté a la IA por las pantallas del instalador, las particiones y los errores que me salían.

Nunca compartas contraseñas ni claves privadas.

| Consulta realizada | Propuesta de la IA | Orden de verificación | Resultado |
|---|---|---|---|
| Cómo crear las particiones | Crear /boot, /, /var y /home | Revisión del resumen del instalador | Se crearon cuatro particiones ext4 |
| Error del repositorio del DVD | Comentar deb cdrom: | sudo apt update | La actualización pudo continuar |
| Fallo al iniciar el agente | Comprobar el canal VirtIO | ls /dev/virtio-ports/ | El directorio no existía |
