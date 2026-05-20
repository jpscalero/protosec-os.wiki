# ❓ Preguntas Frecuentes — ProtoSec OS

## General

**¿ProtoSec OS es gratuito?**
Sí, completamente. Se distribuye bajo licencia GPL-3.0 y puede usarse, modificarse y redistribuirse libremente siguiendo los términos de dicha licencia.

**¿Puedo usar ProtoSec OS en una máquina virtual?**
Sí. Funciona perfectamente en VirtualBox, VMware Workstation/Player y KVM/QEMU. Consulta la [Guía de Instalación](Instalacion) para instrucciones detalladas.

**¿Cuál es la contraseña del usuario live?**
En modo live: usuario `protosec`, contraseña `protosec`.

---

## Construcción de la ISO

**¿Puedo construir la ISO en Ubuntu en lugar de Debian?**
Se recomienda usar Debian 12 Bookworm. En Ubuntu pueden surgir incompatibilidades con live-build. Si usas Ubuntu 22.04 LTS, es posible pero no garantizado.

**¿La construcción falla con error en los hooks?**
Asegúrate de haber dado permisos de ejecución a todos los hooks antes de compilar:
```bash
sudo chmod +x config/hooks/live/*.hook.chroot
```

**¿Cuánto ocupa la ISO final?**
Aproximadamente entre 4 y 7 GB según las herramientas incluidas.

---

## Herramientas

**¿Por qué Metasploit no arranca?**
```bash
# Inicializar la base de datos de Metasploit (necesario una vez)
sudo msfdb init
msfconsole
```

**¿Dónde está el wordlist rockyou.txt?**
```bash
ls /usr/share/wordlists/rockyou.txt
# Si está comprimido:
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
```

**¿Cómo actualizo las firmas de Nmap?**
```bash
sudo nmap --script-updatedb
```

**¿Cómo actualizo Exploit-DB (searchsploit)?**
```bash
sudo searchsploit --update
```

---

## Bases de Datos

**¿Cómo conecto DBeaver a MariaDB?**
1. Abrir DBeaver: `dbeaver`
2. Nueva conexión → MySQL/MariaDB
3. Host: `localhost`, Puerto: `3306`
4. Usuario: `root`, Contraseña: la configurada con `mysql_secure_installation`

**¿Los motores de base de datos arrancan al inicio?**
No por defecto (por seguridad y consumo de recursos). Para habilitar inicio automático:
```bash
sudo systemctl enable mariadb
sudo systemctl enable postgresql
sudo systemctl enable mongod
sudo systemctl enable redis-server
```

---

## Red y VPN

**¿Cómo cambio el puerto SSH?**
```bash
sudo nano /etc/ssh/sshd_config
# Cambiar: Port 22 → Port 2222 (o el que prefieras)
sudo systemctl restart ssh
sudo ufw allow 2222/tcp
sudo ufw delete allow ssh
```

**¿WireGuard no conecta?**
```bash
# Verificar que el módulo del kernel está cargado
sudo modprobe wireguard
lsmod | grep wireguard

# Ver logs de WireGuard
sudo journalctl -u wg-quick@wg0 -f
```

---

## Actualizaciones

**¿Cómo actualizo todo el sistema?**
```bash
sudo protosec-update
# o
sudo update  # alias
```

**¿Con qué frecuencia debo actualizar?**
Se recomienda ejecutar `protosec-update` al menos una vez a la semana para mantener las herramientas de seguridad actualizadas.

---

## Problemas Conocidos

| Problema | Causa | Solución |
|---------|-------|---------|
| Pantalla negra al iniciar KDE | Driver gráfico | Añadir `nomodeset` en boot |
| WireGuard: `RTNETLINK: Operation not supported` | Kernel sin módulo WG | `sudo modprobe wireguard` |
| Docker: `Cannot connect to the Docker daemon` | Servicio no iniciado | `sudo systemctl start docker` |
| Metasploit: `No database connection` | Base de datos no iniciada | `sudo msfdb init && msfdb start` |

---

## ¿No encuentras tu respuesta?

- 🐛 [Abre un Issue en GitHub](https://github.com/jpscalero/protosec-os/issues/new?template=bug_report.md)
- 💬 [Inicia una Discussion](https://github.com/jpscalero/protosec-os/discussions)

---

*← [Volver a la Wiki principal](Home)*