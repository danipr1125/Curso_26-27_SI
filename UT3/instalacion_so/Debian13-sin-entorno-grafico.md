# Instalación de Debian 13 sin entorno Gráfico

@autor:Isaías FL

## Parte A - Ficha de planificación

Configuración que fui eligiendo.

| Pregunta | Tu decisión | Justificación |
|---|---|---|
| Distribución y versión | Debian 13 | Distribución indicada en la práctica. |
| Firmware y tabla de particiones | SeaBIOS | Configuración disponible en la VM. La práctica solicitaba OVMF y GPT. |
| vCPU / RAM / disco | 2 vCPU, 2048 MB de RAM y disco de 24 GiB, unos 25,8 GB. | Recursos disponibles en la máquina utilizada. |
| Esquema de particiones | /boot de 1 GB, / de 10 GB, /var de 10 GB y /home de 4,8 GB. Todas ext4. | Separar el sistema y los archivos. Elegí los tamaños con ayuda de la IA. |
| Nombre del equipo | web01 | Para reconocer la VM. |
| Contraseña de root (sí o vacía) | Dejarla vacía | Para trabajar en el sistema con sudo. |
| Software a instalar | Servidor SSH y utilidades estándar. | Software elegido para esta instalación. |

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

Usé la VM asignada en Proxmox, con 2 núcleos, 2 GB de RAM y unos 25 GB de disco. Instalé Debian 13. No pude cambiar la BIOS porque la opción de editar estaba bloqueada.

## Parte C - Instalación

| Fase | Opción elegida |
|---|---|
| Menú inicial | Install, instalador en modo texto |
| Idioma / país / teclado | Español / España / Español |
| Red | Configuración automática. |
| Nombre / dominio | web01 / dominio vacío |
| Root / usuario | Root sin contraseña para trabajar con sudo. Usuario daniel. |
| Particionado | Manual, cuatro particiones ext4. Se continuó sin swap. |
| Réplica | deb.debian.org, sin proxy |
| tasksel | Servidor SSH y utilidades estándar. |
| GRUB | Instalado en /dev/sda |

### Inicio, red y usuario

Arranqué la ISO y elegí Install. Puse español, España y teclado español. Dejé que la red se configurara automáticamente. Después puse web01 como nombre del equipo y dejé el dominio vacío.

Dejé root sin contraseña para trabajar con sudo y creé mi usuario daniel. La contraseña del usuario es la que uso para entrar y para ejecutar sudo.

![Nombre de dominio](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2833%29.png)

Aquí dejé el dominio vacío.

### Disco y particiones

Elegí el particionado manual y revisé que estaba usando el disco virtual de esta máquina. Este paso es delicado porque al confirmar el formateo se borra lo que hubiera en ese disco. Separé /boot, /, /var y /home.

| Partición | Tamaño aproximado | Tipo | Punto de montaje |
|---|---|---|---|
| /dev/sda1 | 1 GB | Primaria, ext4 | /boot |
| /dev/sda2 | 10 GB | Primaria, ext4 | / |
| /dev/sda3 | 10 GB | Primaria, ext4 | /var |
| /dev/sda4 | 4,8 GB | Primaria, ext4 | /home |

![Resumen del particionado](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2845%29.png)

Aquí revisé el tamaño y el montaje de las cuatro particiones.

### Paquetes y selección de software

Elegí deb.debian.org como réplica y dejé el proxy vacío.

![Réplica de Debian](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2848%29.png)

Elegí esta réplica para descargar los paquetes de Debian.

Para esta máquina elegí servidor SSH y utilidades estándar, dejando el escritorio desmarcado.

Marcar servidor SSH en esta pantalla instala sshd durante la instalación. Si se deja desmarcado, el servidor SSH podría faltar al terminar.

![Pantalla de selección de software](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2850%29.png)

Aquí aparece la pantalla donde revisé los programas que iba a instalar.

### Arranque y final de la instalación

Instalé GRUB en /dev/sda, el disco virtual. Si se elige otro disco o se omite el cargador, el sistema puede fallar al arrancar.

![Instalación del cargador de arranque](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2851%29.png)

Aquí se ve el paso de instalación de GRUB.

![Instalación completada](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2852%29.png)

Aquí terminó la instalación y pude reiniciar la máquina.

![Primer arranque de Debian](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2854%29.png)

Aquí aparece el inicio de sesión en consola.

Durante las pruebas rehice el particionado después de instalar el sistema base. Tuve que volver a instalar el sistema base antes de seguir.

### Qué tuve que revisar con más cuidado

Tuve que fijarme en el disco antes de formatear, porque elegir otro borraría sus datos. También comprobé que la tarjeta de red tuviera una IP y una ruta de salida. Sin conexión fallaba la descarga de paquetes y tampoco podría conectar las dos máquinas por SSH.

En la selección de programas revisé el servidor SSH y las utilidades estándar. Dejé el entorno de escritorio desmarcado para que esta máquina arrancara en consola. El servidor SSH se instala en esa pantalla durante la instalación.

## Parte D - Comprobaciones posteriores

Estos son los comandos de comprobación y sus capturas.

### Identidad del equipo

hostnamectl

![Identidad y versión del sistema web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2856%29.png)

Aquí comprobé el nombre del equipo y la versión de Debian.

### Distribución y versión

cat /etc/os-release

![Distribución y versión de web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2857%29.png)

Aquí se ve que instalé Debian 13.

### Versión del núcleo

uname -r

![Versión del núcleo de web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%283%29.png)

Con esta orden comprobé la versión del núcleo.

### Particiones y sistemas de archivos

lsblk -f

![Particiones y puntos de montaje de web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%287%29.png)

Aquí revisé las particiones y dónde se montan.

### Espacio de la partición raíz

df -h /

![Espacio de la partición raíz de web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%288%29.png)

Aquí comprobé el espacio que ocupa el sistema.

### Montajes configurados

cat /etc/fstab

![Contenido de fstab en web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2811%29.png)

En este archivo aparecen los UUID y los puntos de montaje.

### Interfaces y direcciones IP

ip -br addr

![Dirección IP de ens18 en web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2813%29.png)

Aquí comprobé la dirección IP de la máquina.

### Tabla de rutas

ip route

![Tabla de rutas de web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2816%29.png)

Aquí comprobé la puerta de enlace que usa la máquina.

### Permisos de sudo

sudo -l

![Permisos de sudo de web01](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2817%29.png)

Aquí comprobé que mi usuario puede usar sudo.

### Estado del servicio SSH

systemctl is-active ssh

![Servicio SSH activo](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2818%29.png)

La salida active muestra que el servicio SSH está funcionando.

### Resultados observados

Pude entrar con daniel. El equipo se llama web01, tiene Debian 13 y pude usar sudo. He añadido algunas capturas de las comprobaciones.

### Agente de Proxmox

La práctica pide instalar y activar el agente con estas órdenes.

sudo apt update && sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent

Al actualizar salió un error del DVD. Edité /etc/apt/sources.list y puse # delante de deb cdrom:. Después repetí la orden y pude continuar.

El agente quedó instalado, pero al iniciarlo salió un error. Con ls /dev/virtio-ports/ comprobé que faltaba el directorio.

![Error al iniciar QEMU Guest Agent](../IMG/sinEntornoGr%C3%A1fico/ImagenSEG%20%2824%29.png)

Aquí se ve el error que me salió al iniciar el agente de Proxmox.

## Comprobación final de SSH

Entré con daniel en web01 y escribí ssh-keygen -t ed25519.

![Orden para generar la clave en web01](../IMG/sinEntornoGr%C3%A1fico/Imagen_sshSEG%281%29.png)

Aquí se ve que empecé a crear la clave desde la máquina sin escritorio.

![Resultado de ssh-keygen en web01](../IMG/sinEntornoGr%C3%A1fico/Imagen_sshSEG%282%29.png)

Aquí se crearon id_ed25519 e id_ed25519.pub dentro de /home/daniel/.ssh.

![Archivos de la clave SSH](../IMG/sinEntornoGr%C3%A1fico/Imagen_sshSEG%283%29.png)

Con ls comprobé que estaban los dos archivos. El archivo terminado en .pub es la clave pública.

Después miré la dirección de la máquina con ip -br a.

![Dirección actual de web01](../IMG/sinEntornoGr%C3%A1fico/Imagen_sshSEG%284%29.png)

Aquí ens18 tiene la IP 172.20.1.254.

### Prueba de copia de la clave

![Resultado de la copia de clave realizada](../IMG/sinEntornoGr%C3%A1fico/Imagen_sshSEG%285%29.png)

En esta prueba ejecuté ssh-copy-id daniel@127.20.1.250 y apareció Number of key(s) added: 1. La dirección que escribí empieza por 127 y pertenece al bucle local, así que esta captura no demuestra una conexión a web02. Para la entrega tengo que crear la clave desde web02 y copiarla a web01, usando su IP 172.20.1.254.

### Estado completo del servicio SSH

Ejecuté sudo systemctl status ssh.

![Estado completo del servicio SSH en web01](../IMG/sinEntornoGr%C3%A1fico/Imagen_sshSEG%286%29.png)

Aquí SSH aparece activo y habilitado. También se ve que escucha en el puerto 22.

Estas líneas aparecen en la salida de mi terminal.

ssh.service - OpenBSD Secure Shell server  
Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)  
Active: active (running) since Wed 2026-12-16 11:55:12 CET  
Main PID: 626 (sshd)

## Parte E - Preguntas

### 1. ¿Cuántas particiones ha creado el instalador?

Se crearon manualmente cuatro particiones.

| Partición | Tamaño aproximado | Tipo | Punto de montaje |
|---|---|---|---|
| /dev/sda1 | 1 GB | Primaria, ext4 | /boot |
| /dev/sda2 | 10 GB | Primaria, ext4 | / |
| /dev/sda3 | 10 GB | Primaria, ext4 | /var |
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
 
