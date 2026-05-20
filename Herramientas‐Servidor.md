# 🟢 Herramientas de Servidor — ProtoSec OS

## Servidores Web

```bash
# Nginx — iniciar/parar/estado
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl status nginx
# Configuración: /etc/nginx/nginx.conf
# Sites: /etc/nginx/sites-available/

# Apache2 — iniciar/parar/estado
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl status apache2
# Configuración: /etc/apache2/apache2.conf
# Sites: /etc/apache2/sites-available/
```

---

## Docker CE

```bash
# Verificar instalación
docker --version
docker compose version

# Comandos esenciales
docker ps                          # Contenedores en ejecución
docker ps -a                       # Todos los contenedores
docker images                      # Imágenes descargadas
docker pull ubuntu:22.04           # Descargar imagen
docker run -it ubuntu:22.04 bash   # Ejecutar contenedor interactivo
docker stop            # Parar contenedor
docker rm              # Eliminar contenedor
docker-clean                       # Alias ProtoSec: limpiar todo

# Docker Compose
docker compose up -d               # Levantar servicios en background
docker compose down                # Parar y eliminar servicios
docker compose logs -f             # Ver logs en tiempo real
```

---

## Cockpit — Panel Web de Administración

```bash
# Iniciar Cockpit
sudo systemctl start cockpit
sudo systemctl enable cockpit

# Acceder desde el navegador
# https://localhost:9090
# Usuario: tu usuario del sistema con sudo
```

---

## Grafana — Monitorización

```bash
# Iniciar Grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server

# Acceder desde el navegador
# http://localhost:3000
# Usuario por defecto: admin
# Contraseña por defecto: admin (cambiar en primer acceso)
```

---

## WireGuard VPN

```bash
# Generar par de claves
wg genkey | tee /etc/wireguard/privatekey | wg pubkey > /etc/wireguard/publickey
cat /etc/wireguard/privatekey
cat /etc/wireguard/publickey

# Configuración básica del servidor (/etc/wireguard/wg0.conf)
[Interface]
PrivateKey = 
Address = 10.0.0.1/24
ListenPort = 51820
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = 
AllowedIPs = 10.0.0.2/32

# Iniciar/parar VPN
sudo wg-quick up wg0
sudo wg-quick down wg0
vpnup    # alias ProtoSec
vpndown  # alias ProtoSec

# Ver estado
sudo wg show
```

---

## OpenVPN

```bash
# Iniciar OpenVPN con un perfil .ovpn
sudo openvpn --config perfil.ovpn

# Modo servicio (si está configurado)
sudo systemctl start openvpn@servidor
```

---

## Certbot — SSL gratuito con Let's Encrypt

```bash
# Obtener certificado para un dominio con Nginx
sudo certbot --nginx -d tudominio.com -d www.tudominio.com

# Renovar todos los certificados
sudo certbot renew

# Ver certificados instalados
sudo certbot certificates
```

---

## Ansible — Automatización

```bash
# Verificar instalación
ansible --version

# Ejecutar un ping a todos los hosts del inventario
ansible all -i hosts -m ping

# Ejecutar un playbook
ansible-playbook -i hosts playbook.yml

# Ejecutar un comando ad-hoc
ansible all -i hosts -a "uptime"
```

---

## Samba — Compartición de Archivos

```bash
# Iniciar Samba
sudo systemctl start smbd nmbd

# Añadir usuario Samba
sudo smbpasswd -a usuario

# Configuración: /etc/samba/smb.conf
# Ver recursos compartidos
smbclient -L //localhost -U usuario
```

---

## Netdata — Monitorización en Tiempo Real

```bash
# Iniciar Netdata
sudo systemctl start netdata

# Acceder al dashboard
# http://localhost:19999
```

---

## Resumen de Puertos de Servicios

| Servicio | Puerto | Protocolo |
|----------|--------|-----------|
| Nginx / Apache | 80, 443 | TCP |
| SSH | 22 | TCP |
| MariaDB | 3306 | TCP |
| PostgreSQL | 5432 | TCP |
| MongoDB | 27017 | TCP |
| Redis | 6379 | TCP |
| WireGuard | 51820 | UDP |
| OpenVPN | 1194 | UDP |
| Cockpit | 9090 | TCP |
| Grafana | 3000 | TCP |
| Netdata | 19999 | TCP |
| Docker API | 2376 | TCP |

---

*← [Volver a la Wiki principal](Home)*