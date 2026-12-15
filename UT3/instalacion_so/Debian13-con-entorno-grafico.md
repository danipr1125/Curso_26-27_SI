# P04 - Instalación de Debian con un entorno gráfico

@autor:Isaías fl 

## Parte A - Ficha de planificación

Configuración que fui eligiendo.

| Pregunta | Tu decisión | Justificación |
|---|---|---|
| Distribución y versión | Debian 13 | Distribución indicada en la práctica. |
| Firmware y tabla de particiones | Arranque BIOS y particiones primarias. Pendiente de comprobar el firmware y la tabla con comandos. | Configuración disponible en la VM. La práctica solicitaba OVMF y GPT. |
| vCPU / RAM / disco | Disco de 24 GiB, unos 25,8 GB. CPU y RAM pendientes de comprobar. | Recursos disponibles en la máquina utilizada. |
| Esquema de particiones | /boot de 1 GB, / de 15 GB, /var de 5 GB y /home de 4,8 GB. Todas ext4. | Separar el sistema y los archivos. Elegí los tamaños con ayuda de la IA. |
| Nombre del equipo | web02 | Para reconocer la VM. |
| Contraseña de root (sí o vacía) | Seguí la indicación de dejarla vacía. Falta comprobarlo. | Para usar sudo con mi usuario. |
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

Instalé Debian 13 en la segunda VM, con unos 25 GB de disco. Le puse web02 y elegí GNOME para tener escritorio gráfico. Me falta añadir la captura del resumen de Proxmox.

## Parte C - Instalación

Estas fueron las opciones que elegí.

| Fase | Opción elegida |
|---|---|
| Menú inicial | Graphical install |
| Idioma / país / teclado | Español / España / Español |
| Red | Configuración automática. Después se activó ens18 desde GNOME. |
| Nombre / dominio | web02 / dominio vacío |
| Root / usuario | Seguí la indicación de dejar root sin contraseña. Mi usuario es daniel. |
| Particionado | Manual, cuatro particiones ext4. Se continuó sin swap. |
| Réplica | deb.debian.org, sin proxy |
| tasksel | Entorno de escritorio Debian, GNOME, servidor SSH y utilidades estándar. |
| GRUB | Instalado en /dev/sda |

### Resumen final del particionado

| Partición | Tamaño aproximado | Tipo | Punto de montaje |
|---|---|---|---|
| /dev/sda1 | 1 GB | Primaria, ext4 | /boot |
| /dev/sda2 | 15 GB | Primaria, ext4 | / |
| /dev/sda3 | 5 GB | Primaria, ext4 | /var |
| /dev/sda4 | 4,8 GB | Primaria, ext4 | /home |

Me falta anotar la revisión del particionado con el profesor o un compañero.

La instalación finalizó y se accedió al escritorio GNOME. Queda pendiente confirmar si se retiró la ISO.

## Parte D - Comprobaciones posteriores

Estos son los comandos de comprobación. Me falta pegar las salidas completas.

### Identidad del equipo

~~~bash
hostnamectl
~~~

Me falta añadir la salida.

### Distribución y versión

~~~bash
cat /etc/os-release
~~~

Me falta añadir la salida.

### Versión del núcleo

~~~bash
uname -r
~~~

Me falta añadir la salida.

### Particiones y sistemas de archivos

~~~bash
lsblk -f
~~~

Me falta añadir la salida.

### Espacio de la partición raíz

~~~bash
df -h /
~~~

Me falta añadir la salida.

### Montajes configurados

~~~bash
cat /etc/fstab
~~~

Me falta añadir la salida.

### Interfaces y direcciones IP

~~~bash
ip -br addr
~~~

Me falta añadir la salida.

### Tabla de rutas

~~~bash
ip route
~~~

Me falta añadir la salida.

### Permisos de sudo

~~~bash
sudo -l
~~~

Me falta añadir la salida.

### Estado del servicio SSH

~~~bash
systemctl is-active ssh
~~~

Me falta añadir la salida.

### Resultados observados

Pude entrar al escritorio con daniel y usar sudo. Al principio no tenía conexión. Activé ens18 desde el menú de red y después apareció la IP 172.20.1.251. Lo comprobé con ip -br addr e ip route. Me falta añadir las salidas completas.

### Agente de Proxmox

La práctica pide instalar y activar el agente con estas órdenes.

~~~bash
sudo apt update && sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
~~~

Al actualizar salió un error del DVD. Edité /etc/apt/sources.list y puse # delante de deb cdrom:. Después repetí la orden y pude continuar.

El agente quedó instalado, pero al iniciarlo salió un error. Con ls /dev/virtio-ports/ comprobé que faltaba el directorio. Queda pendiente activar QEMU Guest Agent en Proxmox, porque no podía editar esa opción, y comprobar que aparezca la IP en Resumen.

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

Debian suele usar UUID para identificar las particiones aunque cambie el nombre del disco. Me falta comprobarlo en mi /etc/fstab.

### 3. ¿Qué habría pasado si hubieras puesto contraseña a root? ¿Cómo darías sudo después a tu usuario?

Podría entrar como root con su contraseña. Para dar sudo a mi usuario, entraría como root, instalaría sudo y añadiría daniel al grupo.

~~~bash
su -
apt install sudo
usermod -aG sudo daniel
~~~

Después hay que cerrar la sesión del usuario y volver a entrar.

### 4. ¿Cuánto ha tardado la instalación?

Compáralo después con el clon de la P07.

| Proceso | Tiempo |
|---|---|
| Instalación P04 | Tiempo total sin registrar |
| Clon P07 | Pendiente |

## Uso de IA

Pregunté a la IA por las pantallas del instalador, las particiones y los errores que me salían.

Nunca compartas contraseñas ni claves privadas.

| Consulta realizada | Propuesta de la IA | Orden de verificación | Resultado |
|---|---|---|---|
| Cómo crear las particiones | Crear /boot, /, /var y /home | Revisión del resumen del instalador | Se crearon cuatro particiones ext4 |
| Error del repositorio del DVD | Comentar deb cdrom: | sudo apt update | La actualización pudo continuar |
| Fallo al iniciar el agente | Comprobar el canal VirtIO | ls /dev/virtio-ports/ | El directorio no existía y quedó pendiente activar el agente en Proxmox |
