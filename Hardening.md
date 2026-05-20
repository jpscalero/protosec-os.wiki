# 🔒 Hardening del Sistema — ProtoSec OS

## Capas de Seguridad Activas

ProtoSec OS aplica hardening en múltiples capas desde la instalación:
Capa 1: UFW Firewall          → Deniega todo tráfico entrante por defecto
Capa 2: Fail2Ban              → Bloquea IPs tras intentos fallidos de login
Capa 3: AppArmor              → Control de acceso obligatorio por perfiles
Capa 4: AIDE                  → Detección de cambios en archivos del sistema
Capa 5: auditd                → Registro de eventos de seguridad del kernel
Capa 6: rkhunter/chkrootkit  → Detección de rootkits y malware
Capa 7: SSH hardening         → Configuración OpenSSH endurecida
Capa 8: sysctl hardening      → Parámetros del kernel para seguridad de red

---

## UFW — Firewall

```bash
# Ver estado y reglas activas
sudo ufw status verbose

# Política por defecto (ya configurada)
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Reglas básicas útiles
sudo ufw allow ssh           # Permitir SSH (puerto 22)
sudo ufw allow 80/tcp        # HTTP
sudo ufw allow 443/tcp       # HTTPS
sudo ufw allow 51820/udp     # WireGuard VPN

# Denegar un puerto específico
sudo ufw deny 23/tcp         # Bloquear Telnet

# Eliminar una regla
sudo ufw delete allow 80/tcp

# Recargar UFW
sudo ufw reload
```

> ⚠️ **Recomendación**: Cambia el puerto SSH del 22 a uno personalizado para reducir ataques automatizados.

---

## Fail2Ban — Protección contra Fuerza Bruta

```bash
# Ver estado general
sudo fail2ban-client status

# Ver estado de la jaula SSH
sudo fail2ban-client status sshd

# Desbanear una IP manualmente
sudo fail2ban-client set sshd unbanip <IP>

# Ver IPs actualmente baneadas
sudo fail2ban-client get sshd banip

# Archivo de configuración local (no editar fail2ban.conf)
sudo nano /etc/fail2ban/jail.local
```

Configuración recomendada en `/etc/fail2ban/jail.local`:
```ini
[DEFAULT]
bantime  = 3600    ; 1 hora baneado
findtime = 600     ; Ventana de 10 minutos
maxretry = 3       ; 3 intentos máximo

[sshd]
enabled = true
port    = ssh
logpath = %(sshd_log)s
```

---

## SSH Hardening (/etc/ssh/sshd_config)

```bash
# Ver configuración SSH activa
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|port"

# Editar configuración
sudo nano /etc/ssh/sshd_config
```

Parámetros de seguridad aplicados:
PermitRootLogin no              # No permitir login directo como root
PasswordAuthentication no       # Solo claves SSH (no contraseñas)
MaxAuthTries 3                  # Máximo 3 intentos
ClientAliveInterval 300         # Desconectar tras 5 min inactivo
ClientAliveCountMax 2           # 2 checks antes de desconectar
X11Forwarding no                # No reenvío gráfico
AllowAgentForwarding no         # No reenvío de agente SSH
Protocol 2                      # Solo protocolo SSH v2

```bash
# Generar par de claves SSH (en el cliente, NO en el servidor)
ssh-keygen -t ed25519 -C "protosec@maquina"

# Copiar clave pública al servidor
ssh-copy-id -i ~/.ssh/id_ed25519.pub usuario@servidor

# Reiniciar SSH tras cambios
sudo systemctl restart ssh
```

---

## AppArmor

```bash
# Ver estado de AppArmor
sudo aa-status

# Ver perfiles en modo enforce
sudo aa-status | grep enforce

# Ver perfiles en modo complain
sudo aa-status | grep complain

# Poner un perfil en modo enforce
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx

# Poner un perfil en modo complain (para pruebas)
sudo aa-complain /etc/apparmor.d/usr.sbin.nginx

# Recargar todos los perfiles
sudo systemctl reload apparmor
```

---

## AIDE — Integridad de Archivos

```bash
# Inicializar la base de datos (SOLO hacer una vez tras instalación limpia)
sudo aideinit
sudo cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# Verificar integridad del sistema
sudo aide --check

# Actualizar la base de datos (tras actualizaciones legítimas del sistema)
sudo aide --update
sudo cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db
```

---

## rkhunter y chkrootkit

```bash
# Actualizar base de datos de rkhunter
sudo rkhunter --update

# Escaneo completo con rkhunter
sudo rkhunter --check --sk

# Escaneo con chkrootkit
sudo chkrootkit

# Automatizar escaneo semanal (añadir a cron)
echo "0 3 * * 0 root /usr/bin/rkhunter --check --sk --report-warnings-only --quiet | mail -s 'ProtoSec rkhunter report' root" | sudo tee -a /etc/cron.d/rkhunter
```

---

## auditd — Auditoría del Kernel

```bash
# Ver estado
sudo systemctl status auditd

# Ver logs de auditoría
sudo ausearch -ts today

# Ver intentos de acceso fallidos
sudo ausearch -m USER_LOGIN --success no

# Ver cambios en archivos críticos
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
sudo auditctl -w /etc/shadow -p wa -k shadow_changes

# Ver reglas activas
sudo auditctl -l
```

---

*← [Volver a la Wiki principal](Home)*