# Instalación de Debian 13 sin entorno Gráfico

@autor:Isaías FL

## Parte A - Ficha de planificación

Decisiones seguidas durante la instalación.

| Pregunta | Tu decisión | Justificación |
|---|---|---|
| Distribución y versión | Debian 13 | Distribución indicada en la práctica. |
| Firmware y tabla de particiones | SeaBIOS y tabla MBR, pendiente de verificar con una orden de discos. | Configuración disponible en la VM. La práctica solicitaba OVMF y GPT. |
| vCPU / RAM / disco | 2 vCPU, 2048 MB de RAM y disco de 24 GiB, unos 25,8 GB. | Recursos disponibles en la máquina utilizada. |
| Esquema de particiones | /boot de 1 GB, / de 10 GB, /var de 10 GB y /home de 4,8 GB. Todas ext4. | Separar arranque, sistema, datos variables y archivos personales. Tamaños propuestos durante la ayuda de IA. |
| Nombre del equipo | web01 | Identificar la máquina dentro de Debian. |
| Contraseña de root (sí o vacía) | Se indicó dejarla vacía. Pendiente de comprobar el estado de la cuenta. | Permitir la administración mediante sudo con el usuario inicial. |
| Software a instalar | Servidor SSH y utilidades estándar. | Software elegido para esta instalación. |

## Parte B - Crear la VM

Configuración solicitada por el enunciado. El resumen siguiente recoge los datos disponibles de la VM utilizada.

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

La VM asignada tenía VMID 101242 y nombre p01-dprarem2511-2 en Proxmox. La captura de Hardware mostraba máquina i440fx, BIOS SeaBIOS, controlador VirtIO SCSI single, disco SCSI de 24 GiB, 2 núcleos y 2048 MB de memoria.

net0 era VirtIO y estaba conectada a vmbr10 con VLAN 101. net1 era VirtIO y estaba conectada a p01a24. La ISO conectada era un DVD de Debian 13.

La edición de la BIOS estaba bloqueada. Se continuó con el firmware disponible. La activación de QEMU Guest Agent en Proxmox quedó pendiente.

## Parte C - Instalación

Opciones seguidas durante la instalación.

| Fase | Opción elegida |
|---|---|
| Menú inicial | Install, instalador en modo texto |
| Idioma / país / teclado | Español / España / Español |
| Red | Configuración automática. Interfaz inicial pendiente de confirmar. |
| Nombre / dominio | web01 / dominio vacío |
| Root / usuario | Se indicó dejar root sin contraseña. Usuario utilizado después, daniel. |
| Particionado | Manual, cuatro particiones ext4. Se continuó sin swap. |
| Réplica | deb.debian.org, sin proxy |
| tasksel | Servidor SSH y utilidades estándar. |
| GRUB | Instalado en /dev/sda |

### Resumen final del particionado

| Partición | Tamaño aproximado | Tipo | Punto de montaje |
|---|---|---|---|
| /dev/sda1 | 1 GB | Primaria, ext4 | /boot |
| /dev/sda2 | 10 GB | Primaria, ext4 | / |
| /dev/sda3 | 10 GB | Primaria, ext4 | /var |
| /dev/sda4 | 4,8 GB | Primaria, ext4 | /home |

El enunciado pide revisar el esquema con el profesor o un compañero antes de escribir los cambios. La comparación con el profesor o compañero queda pendiente de documentar.

La instalación finalizó y Debian arrancó mostrando web01 login:. La retirada de la ISO estaba bloqueada en Proxmox.

Se rehízo el particionado después de instalar el sistema base. Fue necesario ejecutar de nuevo Instalar el sistema base antes de continuar.

## Parte D - Comprobaciones posteriores

Comandos de comprobación de la práctica. Las salidas completas que faltan deben incorporarse desde la VM.

### Identidad del equipo

~~~bash
hostnamectl
~~~

Salida completa pendiente de incorporar.

### Distribución y versión

~~~bash
cat /etc/os-release
~~~

Salida completa pendiente de incorporar.

### Versión del núcleo

~~~bash
uname -r
~~~

Salida completa pendiente de incorporar.

### Particiones y sistemas de archivos

~~~bash
lsblk -f
~~~

Salida completa pendiente de incorporar.

### Espacio de la partición raíz

~~~bash
df -h /
~~~

Salida completa pendiente de incorporar.

### Montajes configurados

~~~bash
cat /etc/fstab
~~~

Salida completa pendiente de incorporar.

### Interfaces y direcciones IP

~~~bash
ip -br addr
~~~

Salida completa pendiente de incorporar.

### Tabla de rutas

~~~bash
ip route
~~~

Salida completa pendiente de incorporar.

### Permisos de sudo

~~~bash
sudo -l
~~~

Salida completa pendiente de incorporar.

### Estado del servicio SSH

~~~bash
systemctl is-active ssh
~~~

Salida completa pendiente de incorporar.

### Resultados observados

La salida de hostnamectl mostraba web01, Debian GNU/Linux 13, virtualización QEMU y firmware BIOS. Se inició sesión con daniel y se ejecutaron órdenes administrativas con sudo.

El estado de SSH y las salidas completas de las comprobaciones quedan pendientes de incorporar.

### Agente de Proxmox

Órdenes indicadas por la práctica para instalar y activar el agente.

~~~bash
sudo apt update && sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
~~~

La actualización encontró una entrada del DVD que daba error. Se abrió /etc/apt/sources.list con sudo nano y se añadió # al principio de la línea deb cdrom:. Después se repitió sudo apt update y la instalación del paquete.

El paquete del agente quedó instalado. La orden de activación mostró un aviso sobre la unidad y un fallo de dependencia.

Se comprobó el canal con ls /dev/virtio-ports/. El directorio no existía.

Quedó pendiente activar QEMU Guest Agent en las opciones de la VM de Proxmox y apagar e iniciar de nuevo la máquina. La edición estaba bloqueada. La comprobación de la IP en el Resumen de Proxmox sigue pendiente.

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

Pendiente de confirmar con la salida real del archivo. En una instalación habitual de Debian se utilizan UUID para identificar los sistemas de archivos aunque cambien nombres de dispositivo como /dev/sda1.

### 3. ¿Qué habría pasado si hubieras puesto contraseña a root? ¿Cómo darías sudo después a tu usuario?

Se habría habilitado el acceso a root mediante contraseña. El usuario inicial podría necesitar que se le concedieran permisos sudo. Desde una sesión de root se puede instalar sudo y añadir el usuario a ese grupo.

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

Se utilizó IA para interpretar pantallas, proponer tamaños de particiones y diagnosticar errores.

Nunca compartas contraseñas ni claves privadas.

| Consulta realizada | Propuesta de la IA | Orden de verificación | Resultado |
|---|---|---|---|
| Cómo crear las particiones | Crear /boot, /, /var y /home | Revisión del resumen del instalador | Se crearon cuatro particiones ext4 |
| Error del repositorio del DVD | Comentar deb cdrom: | sudo apt update | La actualización pudo continuar |
| Fallo al iniciar el agente | Comprobar el canal VirtIO | ls /dev/virtio-ports/ | El directorio no existía y quedó pendiente activar el agente en Proxmox |
 
