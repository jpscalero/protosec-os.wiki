# 🛡️ ProtoSec OS — Wiki Oficial

██████╗ ██████╗  ██████╗ ████████╗ ██████╗ ███████╗ ██████╗
██╔══██╗██╔══██╗██╔═══██╗╚══██╔══╝██╔═══██╗██╔════╝██╔════╝
██████╔╝██████╔╝██║   ██║   ██║   ██║   ██║███████╗█████╗
██╔═══╝ ██╔══██╗██║   ██║   ██║   ██║   ██║╚════██║██╔══╝
██║     ██║  ██║╚██████╔╝   ██║   ╚██████╔╝███████║███████╗
╚═╝     ╚═╝  ╚═╝ ╚═════╝    ╚═╝    ╚═════╝ ╚══════╝╚══════╝

> **"Hack. Analyze. Deploy."**
> Distribución GNU/Linux basada en Debian 12 Bookworm para pentesting, bases de datos y servidor autoalojado.

---

## 🗂️ Navegación de la Wiki

| Sección | Descripción |
|---------|-------------|
| 📖 [Descripción del Proyecto](Descripcion-del-Proyecto) | Qué es ProtoSec OS y por qué existe |
| ⚙️ [Construcción de la ISO](Construccion-ISO) | Cómo compilar la ISO desde cero |
| 💿 [Instalación](Instalacion) | Instalar ProtoSec en físico, VM o VPS |
| 🔴 [Herramientas de Pentesting](Herramientas-Pentesting) | Todas las herramientas de seguridad ofensiva y defensiva |
| 🟠 [Herramientas de Bases de Datos](Herramientas-Bases-de-Datos) | SGBD, clientes gráficos y CLI avanzados |
| 🟢 [Herramientas de Servidor](Herramientas-Servidor) | Stack web, contenedores, VPN, monitorización |
| ⌨️ [Alias y Comandos](Alias-y-Comandos) | Todos los atajos predefinidos del sistema |
| 🔒 [Hardening del Sistema](Hardening) | Guía completa de bastionado y seguridad |
| 🌐 [Configuración de Red y VPN](Red-y-VPN) | WireGuard, OpenVPN, UFW, SSH |
| 🗄️ [Configuración de Bases de Datos](Configuracion-Bases-de-Datos) | Setup inicial de MariaDB, PostgreSQL, MongoDB, Redis |
| 🔄 [Actualización del Sistema](Actualizacion) | Cómo mantener ProtoSec al día |
| 🗺️ [Roadmap](Roadmap) | Versiones futuras y características planificadas |
| 🤝 [Contribuir](Contribuir) | Cómo participar en el desarrollo |
| ❓ [FAQ](FAQ) | Preguntas frecuentes y solución de problemas |

---

## ⚡ Inicio Rápido

```bash
# Clonar el repositorio
git clone https://github.com/jpscalero/protosec-os.git
cd protosec-os

# Instalar dependencias de construcción (en Debian 12)
sudo apt-get install -y live-build debootstrap squashfs-tools xorriso

# Construir la ISO
sudo bash build.sh
```

---

## 📊 Estado del Proyecto

| Componente | Estado |
|-----------|--------|
| Base del sistema (Debian 12) | ✅ Implementado |
| Escritorio KDE Plasma 5 | ✅ Implementado |
| Suite de pentesting | ✅ Implementado |
| Motores de bases de datos | ✅ Implementado |
| Stack de servidor | ✅ Implementado |
| Scripts del sistema | ✅ Implementado |
| Tema visual ProtoSec | ✅ Implementado |
| Instalador Calamares | 🔄 En progreso (v1.1) |
| Modo headless (sin GUI) | 📋 Planificado (v1.2) |
| Kernel personalizado | 💡 Idea futura (v2.0) |

---

## 🔗 Enlaces Rápidos

- 🏠 [Repositorio principal](https://github.com/jpscalero/protosec-os)
- 🐛 [Reportar un bug](https://github.com/jpscalero/protosec-os/issues/new?template=bug_report.md)
- 💡 [Solicitar una herramienta](https://github.com/jpscalero/protosec-os/issues/new?template=tool_request.md)
- 📋 [Ver el Roadmap](https://github.com/jpscalero/protosec-os/issues)
- 📜 [CHANGELOG](https://github.com/jpscalero/protosec-os/blob/main/CHANGELOG.md)

---

*Wiki mantenida por [@jpscalero](https://github.com/jpscalero) — ProtoSec OS © 2026 — Licencia GPL-3.0*