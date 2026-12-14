# P04 · Instalación de Debian con un entorno gráfico

@autor:Isaías fl 

## Parte A · Ficha de planificación

Completa la tabla antes de crear la máquina virtual.

| Pregunta | Tu decisión | Justificación |
|---|---|---|
| Distribución y versión | | |
| Firmware y tabla de particiones | | |
| vCPU / RAM / disco | | |
| Esquema de particiones | | |
| Nombre del equipo | | |
| Contraseña de root (sí o vacía) | | |
| Software a instalar | | |

## Parte B · Crear la VM

Utiliza el VMID asignado por el profesor.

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

Copia aquí el resumen antes de confirmar la creación de la VM.

## Parte C · Instalación

Abre la Consola y sigue las fases del T4, apartado 5. Anota cada pantalla y la opción elegida.

| Fase | Opción elegida |
|---|---|
| Menú inicial | |
| Idioma / país / teclado | |
| Red | |
| Nombre / dominio | |
| Root / usuario | |
| Particionado | |
| Réplica | |
| tasksel | |
| GRUB | |

### Resumen final del particionado

Copia aquí el resumen final.

> **Punto de control.** Antes de «Escribir los cambios en los discos», llama al profesor o compara el esquema de particiones con un compañero.

Al terminar, entra en **Hardware → CD/DVD → No usar ningún medio**, o retira la ISO, y reinicia.

## Parte D · Comprobaciones posteriores

Inicia sesión con tu usuario y ejecuta los siguientes comandos. Copia sus salidas.

### Identidad del equipo

~~~bash
hostnamectl
~~~

**Salida**

~~~text
~~~

### Distribución y versión

~~~bash
cat /etc/os-release
~~~

**Salida**

~~~text
~~~

### Versión del núcleo

~~~bash
uname -r
~~~

**Salida**

~~~text
~~~

### Particiones y sistemas de archivos

~~~bash
lsblk -f
~~~

**Salida**

~~~text
~~~

### Espacio de la partición raíz

~~~bash
df -h /
~~~

**Salida**

~~~text
~~~

### Montajes configurados

~~~bash
cat /etc/fstab
~~~

**Salida**

~~~text
~~~

### Interfaces y direcciones IP

~~~bash
ip -br addr
~~~

**Salida**

~~~text
~~~

### Tabla de rutas

~~~bash
ip route
~~~

**Salida**

~~~text
~~~

### Permisos de sudo

~~~bash
sudo -l
~~~

**Salida**

~~~text
~~~

### Estado del servicio SSH

~~~bash
systemctl is-active ssh
~~~

**Salida**

~~~text
~~~

### Agente de Proxmox

Instala el agente y comprueba que Proxmox muestra la IP en **Resumen**.

~~~bash
sudo apt update && sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
~~~

**Salidas y comprobación de la IP en Proxmox**

~~~text
~~~

## Parte E · Preguntas

### 1. ¿Cuántas particiones ha creado el instalador?

Indica el tamaño, tipo y punto de montaje de cada una.

| Partición | Tamaño | Tipo | Punto de montaje |
|---|---|---|---|
| | | | |

### 2. ¿Qué identificador usa `/etc/fstab` para cada partición y por qué?

### 3. ¿Qué habría pasado si hubieras puesto contraseña a root? ¿Cómo darías sudo después a tu usuario?

### 4. ¿Cuánto ha tardado la instalación?

Compáralo después con el clon de la P07.

| Proceso | Tiempo |
|---|---|
| Instalación P04 | |
| Clon P07 | |

## Uso de IA

Puedes usar Jarvis o una IA de Internet para interpretar errores y salidas. Anota qué preguntaste, qué propuso y con qué orden lo verificaste.

Nunca compartas contraseñas ni claves privadas.

| Consulta realizada | Propuesta de la IA | Orden de verificación | Resultado |
|---|---|---|---|
| | | | |
