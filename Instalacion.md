# 💿 Guía de Instalación — ProtoSec OS

## Opción 1 — Uso en Modo Live (sin instalar)

ProtoSec OS puede usarse completamente sin instalación, arrancando directamente desde USB.

**Usuario live por defecto:**
- Usuario: `protosec`
- Contraseña: `protosec`
- Root: `sudo su` (sin contraseña adicional en modo live)

---

## Opción 2 — Crear USB Booteable

### En Linux:
```bash
# Identificar tu USB (reemplaza sdX por tu dispositivo real, ej: sdb)
lsblk

# Escribir la ISO al USB
sudo dd if=ProtoSec-1.0-amd64.iso of=/dev/sdX bs=4M status=progress conv=fdatasync && sync
```

### En Windows:
Usar **Balena Etcher** (gratuito): https://www.balena.io/etcher/
1. Seleccionar la ISO de ProtoSec
2. Seleccionar el USB de destino
3. Hacer click en "Flash!"

### En macOS:
```bash
# Convertir y escribir
sudo dd if=ProtoSec-1.0-amd64.iso of=/dev/rdiskX bs=4m && sync
```

---

## Opción 3 — Instalación en Disco Físico o SSD

### Configurar BIOS/UEFI para arrancar desde USB:

1. Reiniciar el ordenador
2. Pulsar `F2`, `F12`, `DEL` o `ESC` durante el POST (depende del fabricante)
3. En el menú de arranque, seleccionar el USB de ProtoSec
4. Deshabilitar **Secure Boot** si está activado

### Proceso de instalación:

1. Seleccionar **"Install ProtoSec OS"** en el menú de arranque
2. Seleccionar idioma: **Español**
3. Configurar teclado: **Español**
4. Configurar red (DHCP automático o manual)
5. Elegir esquema de particionado:
   - **Automático con LVM** (recomendado para principiantes)
   - **Automático con LVM + cifrado LUKS** (recomendado para seguridad máxima)
   - **Manual** (para usuarios avanzados)
6. Particionado recomendado:

| Partición | Tamaño | Sistema de archivos | Descripción |
|-----------|--------|---------------------|-------------|
| `/boot` | 512 MB | ext4 | Archivos de arranque |
| `/` (raíz) | 30 GB mínimo | ext4 | Sistema operativo |
| `swap` | = RAM (máx. 4 GB) | swap | Memoria virtual |
| `/home` | Resto del disco | ext4 | Datos del usuario |

7. Crear usuario administrador
8. Configurar contraseña de root
9. Esperar la instalación (~15-30 minutos)
10. Reiniciar y retirar el USB

### Configuración post-instalación:

```bash
# Ejecutar el asistente de configuración inicial
sudo protosec-setup
```

---

## Opción 4 — Instalación en VirtualBox
Máquina nueva:

Nombre: ProtoSec OS
Tipo: Linux
Versión: Debian (64-bit)
RAM: 4096 MB (mínimo) / 8192 MB (recomendado)
Disco: 60 GB, dinámico, VDI

Configuración adicional:

Sistema → Procesador: 2 CPUs mínimo
Sistema → EFI: activado
Pantalla → Memoria de vídeo: 128 MB
Red → Adaptador 1: NAT
Red → Adaptador 2: Red solo anfitrión (para acceder desde el host)
Almacenamiento → Añadir ProtoSec-1.0-amd64.iso como óptico


---

## Opción 5 — Instalación en VPS/Servidor Dedicado

```bash
# Desde el panel de control de tu VPS, montar la ISO de ProtoSec
# como imagen de instalación (la mayoría de proveedores permiten
# subir ISOs personalizadas: Hetzner, OVH, Contabo, etc.)

# Tras la instalación base, ejecutar:
sudo protosec-setup
```

---

## Verificar la Integridad de la ISO

```bash
# Descargar el archivo de checksums
wget https://github.com/jpscalero/protosec-os/releases/download/v1.0.0-alpha/checksums.txt

# Verificar
sha256sum --check checksums.txt
```

---

*← [Volver a la Wiki principal](Home)*