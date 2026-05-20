# 📖 Descripción del Proyecto — ProtoSec OS

## ¿Qué es ProtoSec OS?

**ProtoSec OS** es una distribución GNU/Linux live avanzada, basada en **Debian 12 Bookworm (stable, 64-bit)** con escritorio **KDE Plasma 5**, diseñada para unificar tres disciplinas que habitualmente requieren sistemas separados:

1. **🔴 Pentesting y auditoría de seguridad** — ofensiva y defensiva
2. **🟠 Administración de bases de datos** — relacionales, NoSQL y en memoria
3. **🟢 Servidor autoalojado gratuito** — web, contenedores, VPN, monitorización

---

## ¿Por qué ProtoSec y no Kali Linux?

| Característica | Kali Linux | ProtoSec OS |
|----------------|-----------|-------------|
| Enfoque | Solo pentesting | Pentesting + BD + Servidor |
| Base | Debian Testing (rolling) | Debian 12 Stable |
| Estabilidad | Media (rolling) | Alta (stable) |
| Escritorio | XFCE / GNOME | KDE Plasma 5 |
| Idioma nativo | Inglés | Español |
| Bases de datos integradas | No | MariaDB, PostgreSQL, MongoDB, Redis |
| Stack de servidor | No | Nginx, Docker, WireGuard, Cockpit |
| Scripts administrativos | Básicos | protosec-tools, protosec-setup, protosec-update |
| Personalización visual | Estándar | Tema ProtoSec (paleta cyberpunk) |

---

## Arquitectura del Sistema
┌─────────────────────────────────────────────────────┐
│                    ProtoSec OS                       │
├──────────────┬──────────────────┬───────────────────┤
│  PENTESTING  │   BASES DE DATOS │     SERVIDOR      │
│              │                  │                   │
│  Metasploit  │  MariaDB         │  Nginx / Apache   │
│  Nmap        │  PostgreSQL      │  Docker CE        │
│  Wireshark   │  MongoDB         │  WireGuard VPN    │
│  Burp Suite  │  Redis           │  Cockpit          │
│  Sqlmap      │  DBeaver CE      │  Grafana          │
│  Hydra       │  pgAdmin 4       │  Ansible          │
│  Ghidra      │  MongoDB Compass │  Nextcloud        │
│  John        │  mycli / pgcli   │  Gitea            │
├──────────────┴──────────────────┴───────────────────┤
│              KDE Plasma 5 + Konsole + Zsh            │
│         Starship Prompt + Oh-My-Zsh + Aliases        │
├─────────────────────────────────────────────────────┤
│           Debian 12 Bookworm (stable, amd64)         │
└─────────────────────────────────────────────────────┘

---

## Paleta Visual ProtoSec

| Uso | Color | Hex |
|-----|-------|-----|
| Color primario (terminal, acentos) | 🟢 Verde terminal | `#00FF41` |
| Fondo principal | ⚫ Negro profundo | `#0D0D0D` |
| Color de acento / advertencia | 🟠 Naranja | `#FF6B35` |
| Fondo de ventanas | 🔵 Azul noche oscuro | `#1A1A2E` |
| Texto principal | ⚪ Gris claro | `#E0E0E0` |

---

## Estructura de Archivos del Proyecto
protosec-os/
├── .github/          → Workflows CI/CD GitHub Actions + templates de issues
├── .gitlab/          → Templates GitLab + pipeline CI/CD
├── assets/           → Logos SVG y wallpapers
├── auto/             → Scripts de configuración live-build
├── config/
│   ├── hooks/live/   → Hooks de personalización durante la build
│   ├── includes.chroot/ → Archivos que se copian al sistema final
│   └── package-lists/ → Listas de paquetes por categoría
├── docs/             → Documentación extendida
├── scripts/          → Scripts auxiliares (generador de wallpaper, etc.)
├── build.sh          → Script principal de construcción de la ISO
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE           → GPL-3.0
├── README.md
└── SECURITY.md

---

*← [Volver a la Wiki principal](Home)*