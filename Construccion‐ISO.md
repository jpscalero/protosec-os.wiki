# ⚙️ Construcción de la ISO desde Cero

## Requisitos del Sistema Host

Para compilar la ISO necesitas un sistema **Debian 12 Bookworm** (físico, VM o WSL2 con Debian).

| Recurso | Mínimo | Recomendado |
|---------|--------|-------------|
| OS host | Debian 12 Bookworm | Debian 12 Bookworm |
| RAM | 4 GB | 8 GB |
| Espacio libre en disco | 20 GB | 40 GB (SSD preferible) |
| Conexión a internet | Obligatoria | Obligatoria |
| Usuario | root o sudo | root |

---

## Paso 1 — Preparar el sistema host

```bash
# Actualizar el sistema base
sudo apt-get update && sudo apt-get upgrade -y

# Instalar todas las dependencias de live-build
sudo apt-get install -y \
  live-build \
  debootstrap \
  squashfs-tools \
  xorriso \
  isolinux \
  syslinux-efi \
  grub-efi-amd64-bin \
  mtools \
  git \
  curl \
  wget
```

---

## Paso 2 — Clonar el repositorio

```bash
git clone https://github.com/jpscalero/protosec-os.git
cd protosec-os
```

---

## Paso 3 — Dar permisos de ejecución

```bash
sudo chmod +x build.sh
sudo chmod +x auto/config auto/build auto/clean
sudo chmod +x config/hooks/live/*.hook.chroot
```

---

## Paso 4 — Ejecutar la construcción

```bash
# Ejecutar como root
sudo bash build.sh
```

El script `build.sh` realizará automáticamente:

1. ✅ Comprobación de dependencias instaladas
2. ✅ Limpieza de construcciones anteriores (`lb clean`)
3. ✅ Configuración de live-build (`lb config`)
4. ✅ Construcción completa del sistema (`lb build`)
5. ✅ Renombrado de la ISO a `ProtoSec-1.0-amd64.iso`
6. ✅ Cálculo del hash SHA256 de verificación
7. ✅ Registro completo en `build.log`

---

## Paso 5 — Resultado esperado
protosec-os/
└── ProtoSec-1.0-amd64.iso    ← ISO híbrida UEFI + BIOS (~4-7 GB)
└── ProtoSec-1.0-amd64.iso.sha256
└── build.log

---

## Tiempo estimado de construcción

| Conexión | RAM host | Tiempo estimado |
|----------|----------|-----------------|
| 100 Mbps + SSD + 8 GB RAM | Rápida | ~45-90 minutos |
| 50 Mbps + HDD + 4 GB RAM | Lenta | ~2-4 horas |

> ⚠️ El tiempo varía significativamente según la velocidad de descarga de paquetes.

---

## Solución de Errores Comunes

### Error: `lb: command not found`
```bash
sudo apt-get install -y live-build
```

### Error: `debootstrap failed`
```bash
# Verificar que el mirror de Debian es accesible
curl -I http://deb.debian.org/debian/
# Si no responde, cambiar mirror en auto/config
```

### Error: `No space left on device`
```bash
# Limpiar construcción anterior y espacio
sudo lb clean --purge
df -h  # Verificar espacio disponible (mínimo 20 GB libres)
```

### Error en hook `0030-tools-config`
```bash
# Revisar el log completo
cat build.log | grep -i error
# Ejecutar con debug
sudo bash -x build.sh 2>&1 | tee build-debug.log
```

### Error: `chroot: failed to run command`
```bash
# Asegurarse de que no hay procesos chroot activos previos
sudo umount -lf chroot/proc chroot/sys chroot/dev/pts 2>/dev/null
sudo lb clean
sudo bash build.sh
```

---

## Probar la ISO en VirtualBox

1. Abrir VirtualBox → Nueva máquina virtual
2. Tipo: **Linux**, Versión: **Debian (64-bit)**
3. RAM: mínimo **4096 MB**
4. Disco duro: **60 GB** (dinámico)
5. En Configuración → Almacenamiento → añadir `ProtoSec-1.0-amd64.iso` como óptico
6. En Configuración → Sistema → habilitar **EFI** (recomendado)
7. Iniciar la máquina

## Probar la ISO en VMware Workstation

1. Crear nueva VM → Installer disc image file → seleccionar `ProtoSec-1.0-amd64.iso`
2. Guest OS: **Linux → Debian 11.x 64-bit** (o Debian 12 si aparece)
3. RAM: **4096 MB** mínimo
4. Disco: **60 GB**
5. Habilitar **Virtualize Intel VT-x/EPT** en CPU options

---

## Modificar las Listas de Paquetes

Para añadir o quitar herramientas antes de compilar:

```bash
# Añadir un paquete de pentesting
echo "nombre-paquete" >> config/package-lists/pentesting.list.chroot

# Añadir una herramienta de base de datos
echo "nombre-paquete" >> config/package-lists/databases.list.chroot

# Añadir una herramienta de servidor
echo "nombre-paquete" >> config/package-lists/server.list.chroot
```

---

*← [Volver a la Wiki principal](Home)*