# Comandos RHEL, Rocky y Oracle Linux

Guía de referencia con 962 comandos para administrar servidores de la familia Red Hat, versiones 9 y 10: Rocky Linux, AlmaLinux, Oracle Linux y Red Hat Enterprise Linux. Es una sola página HTML, en español, con glosario lateral, buscador y botón para copiar cada comando.

![Página Comandos RHEL, Rocky y Oracle Linux en tema oscuro, con el glosario a la izquierda, el buscador y el gráfico de qué está llenando /var](captura.png)

## Características

- **Glosario lateral** por temas o de la A a la Z.
- **Buscador** que filtra mientras escribís, resalta coincidencias y sugiere el comando correcto si hay un error de tipeo.
- **Nivel de impacto** en cada comando, para saber qué hace antes de ejecutarlo.
- **Diferencias entre distribuciones:** repositorios, EPEL, registro y kernel en Rocky, AlmaLinux, Oracle Linux y RHEL.
- **SELinux por casos:** cómo encontrar qué bloqueó y resolverlo sin desactivarlo.
- **Calculadora de `chmod`** con permisos en octal y simbólico.
- **Guías paso a paso** para detectar qué llena una partición, qué satura el servidor o cómo reemplazar un disco en RAID.
- **Tema claro y oscuro** según el sistema, y diseño adaptado a celulares.
- **Sin instalación** ni dependencias de JavaScript.

## Uso

Descargá `index.html` y abrilo en el navegador, o cloná el repositorio:

```bash
git clone https://github.com/martinsg1987/REPOSITORIO.git
cd REPOSITORIO
xdg-open index.html
```

Funciona sin conexión. Solo la tipografía se descarga de Google Fonts; sin internet usa la del sistema.

| Atajo | Acción |
|---|---|
| `/` | Ir al buscador |
| `Esc` | Limpiar la búsqueda |

### Publicar con GitHub Pages

1. En el repositorio, entrá a **Settings > Pages**.
2. En **Source**, elegí **Deploy from a branch**.
3. Seleccioná la rama `main` y la carpeta `/ (root)`, y guardá.

La página queda en `https://martinsg1987.github.io/REPOSITORIO/`.

## Contenido

| Área | Temas |
|---|---|
| Diagnóstico | Qué llena una partición, qué satura el servidor, logs con rsyslog y journal |
| Archivos | Carpetas y archivos, copiar y transferir (`cp`, `scp`, `rsync`), comparar (`diff`), buscar y procesar texto |
| Accesos | Permisos y ACL, usuarios, grupos, sudo, unión a Active Directory |
| Almacenamiento | Discos, montaje, LVM y XFS, RAID con `mdadm`, compresión y backup |
| Sistema | Kernel y arranque, procesos, servicios systemd, tareas programadas, información del sistema, hora y NTP con chrony |
| Paquetes | Repositorios, suscripción y EPEL, DNF y RPM |
| Contenedores | Podman, Docker y Compose, Kubernetes |
| Bases de datos | MariaDB, PostgreSQL |
| Red y seguridad | NetworkManager, firewalld, SELinux, Fail2ban, SSH, auditoría de seguridad, `auditd`, USBGuard |

## Niveles de impacto

| Etiqueta | Significado |
|---|---|
| **Consulta** | No cambia la configuración del sistema |
| **Modifica** | Cambia archivos, servicios o configuración |
| **Riesgo** | Puede borrar datos, cortar un servicio o dejarte sin acceso |

## Antes de ejecutar

- Reemplazá los valores de ejemplo: `juan`, `soporte`, `/srv/datos`, `vg0`, `eth0`, `/dev/sdb`, `empresa.local`, `192.168.1.0/24`.
- Los ejemplos de repositorios son para la versión 10: en la 9, cambiá el número.
- Probá primero en un laboratorio los comandos marcados como **Riesgo**.
- En producción, verificá que tengas un backup restaurable, acceso por consola y una forma de volver atrás.
- Algunos comandos requieren paquetes adicionales o EPEL; la descripción lo indica.

## Validación

Se comprobó la sintaxis de los comandos y, con las herramientas reales instaladas en otra distribución, las opciones de `dnf`, `firewalld`, `nmcli`, `semanage`, `podman`, `kubectl`, `auditd` y USBGuard. No se ejecutaron en un RHEL, Rocky u Oracle Linux real. Se ofrecen como referencia, sin garantía.

## Agregar o corregir comandos

Los comandos están en `index.html`, dentro del bloque `<script type="text/plain" id="data">`, con una línea por comando:

```text
# id | Título de la sección | Descripción
~ Subtítulo
? comando :: Descripción de un comando de consulta
+ comando :: Descripción de un comando que modifica
! comando :: Descripción de un comando de riesgo
> Nota o advertencia
```

El glosario, el índice A–Z y el buscador se actualizan solos.

Para colaborar, abrí un *issue* o un *pull request* e indicá en qué distribución y versión probaste el comando.

## Proyectos relacionados

- [Comandos Debian](https://github.com/martinsg1987/comandosdebian)
- [Comandos Proxmox VE y PBS](https://github.com/martinsg1987/comandosproxmox)

## Autor

**Jose M. Salazar G.**
Sysadmin-Tec. Sup. Ciberseguridad-Soporte IT

Proyecto independiente, sin relación con Red Hat, Oracle, la Rocky Enterprise Software Foundation ni la AlmaLinux OS Foundation. Las marcas pertenecen a sus dueños.
