# ⌨️ Alias y Comandos del Sistema — ProtoSec OS

## Alias Predefinidos en Zsh/Bash

Todos los alias están definidos en `~/.zshrc` y `~/.bashrc`.

### Seguridad y Red

| Alias | Comando completo | Descripción |
|-------|-----------------|-------------|
| `scan` | `nmap -sV -sC -T4` | Escaneo rápido con detección de versión y scripts |
| `fullscan` | `nmap -sV -sC -p- -T4 -A` | Escaneo completo de todos los puertos |
| `ports` | `ss -tulpn` | Puertos en escucha con PIDs |
| `myip` | `ip a && echo "IP Pública: $(curl -s ifconfig.me)"` | IP local y pública |
| `ip-public` | `curl -s https://ifconfig.me` | Solo IP pública |

### Sistema

| Alias | Comando completo | Descripción |
|-------|-----------------|-------------|
| `sysinfo` | `fastfetch` | Información del sistema con arte ASCII |
| `update` | `sudo protosec-update` | Actualizar todo el sistema ProtoSec |
| `tools` | `protosec-tools` | Menú interactivo de herramientas |
| `setup` | `sudo protosec-setup` | Asistente de configuración |
| `cls` | `clear` | Limpiar terminal |
| `ll` | `ls -lah --color=auto` | Listado detallado con colores |
| `..` | `cd ..` | Subir un directorio |
| `...` | `cd ../..` | Subir dos directorios |

### Bases de Datos

| Alias | Comando completo | Descripción |
|-------|-----------------|-------------|
| `db-status` | `sudo systemctl status mariadb postgresql mongod redis-server` | Estado de todos los motores |
| `dbup` | `sudo systemctl start mariadb postgresql mongod redis-server` | Iniciar todos los motores |
| `dbdown` | `sudo systemctl stop mariadb postgresql mongod redis-server` | Parar todos los motores |

### Servidor

| Alias | Comando completo | Descripción |
|-------|-----------------|-------------|
| `serverup` | `sudo systemctl start nginx docker` | Iniciar servicios web |
| `serverdown` | `sudo systemctl stop nginx docker` | Parar servicios web |
| `vpnup` | `sudo wg-quick up wg0` | Conectar WireGuard VPN |
| `vpndown` | `sudo wg-quick down wg0` | Desconectar WireGuard VPN |
| `docker-clean` | `docker system prune -af` | Limpiar Docker completamente |

---

## Scripts del Sistema ProtoSec

### `protosec-update`
```bash
sudo protosec-update
# o
sudo update
```
Actualiza: paquetes apt, herramientas pip, herramientas gem, repositorios de exploits, y limpia el sistema.

### `protosec-tools`
```bash
protosec-tools
# o simplemente
tools
```
Menú interactivo Whiptail con acceso a todas las herramientas organizadas por categoría.

### `protosec-setup`
```bash
sudo protosec-setup
```
Asistente inicial de configuración: red, bases de datos, VPN, hardening, servicios de arranque.

---

## Prompt Starship (configuración ProtoSec)

El prompt muestra en tiempo real:
- 🕐 Hora actual
- 👤 `usuario@hostname` en verde `#00FF41`
- 📁 Directorio actual (ruta acortada)
- 🌿 Rama Git activa (si estás en un repositorio)
- 🐍 Entorno virtual Python activo (si lo hay)
- ✅/❌ Estado del último comando (verde si OK, rojo si error)

Archivo de configuración: `~/.config/starship.toml`

---

## Plugins Oh-My-Zsh Activos

| Plugin | Función |
|--------|---------|
| `git` | Alias y funciones para Git |
| `sudo` | Pulsar `ESC ESC` para añadir `sudo` al comando anterior |
| `zsh-autosuggestions` | Sugerencias de comandos basadas en historial |
| `zsh-syntax-highlighting` | Colorea la sintaxis del comando en tiempo real |
| `colored-man-pages` | Páginas `man` con colores |
| `command-not-found` | Sugiere paquete apt cuando el comando no existe |
| `docker` | Autocompletado de comandos Docker |
| `python` | Detecta y muestra entornos virtuales Python |
| `history` | Búsqueda avanzada en historial con `h` |

---

*← [Volver a la Wiki principal](Home)*