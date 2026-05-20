# 🟠 Herramientas de Bases de Datos — ProtoSec OS

## Motores de Bases de Datos Instalados

| Motor | Tipo | Puerto | Archivo config |
|-------|------|--------|----------------|
| **MariaDB** | SQL relacional | 3306 | `/etc/mysql/mariadb.conf.d/` |
| **PostgreSQL** | SQL relacional avanzado | 5432 | `/etc/postgresql/*/main/` |
| **MongoDB** | NoSQL documental | 27017 | `/etc/mongod.conf` |
| **Redis** | NoSQL clave-valor en memoria | 6379 | `/etc/redis/redis.conf` |
| **SQLite** | SQL embebido (sin servidor) | N/A | Archivo `.db` local |

---

## Gestión de Servicios

```bash
# MariaDB
sudo systemctl start mariadb
sudo systemctl stop mariadb
sudo systemctl status mariadb

# PostgreSQL
sudo systemctl start postgresql
sudo systemctl stop postgresql
sudo systemctl status postgresql

# MongoDB
sudo systemctl start mongod
sudo systemctl stop mongod
sudo systemctl status mongod

# Redis
sudo systemctl start redis-server
sudo systemctl stop redis-server
sudo systemctl status redis-server

# Ver estado de TODOS a la vez
db-status   # alias ProtoSec
```

---

## MariaDB — Configuración Inicial

```bash
# Iniciar el servicio
sudo systemctl start mariadb

# Asistente de seguridad inicial (obligatorio en primer uso)
sudo mysql_secure_installation

# Conectar como root
sudo mysql -u root -p

# Comandos básicos dentro de MySQL
SHOW DATABASES;
CREATE DATABASE protosec_db;
CREATE USER 'usuario'@'localhost' IDENTIFIED BY 'contraseña_segura';
GRANT ALL PRIVILEGES ON protosec_db.* TO 'usuario'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## PostgreSQL — Configuración Inicial

```bash
# Iniciar el servicio
sudo systemctl start postgresql

# Conectar como usuario postgres del sistema
sudo -u postgres psql

# Comandos básicos dentro de psql
\l                          -- Listar bases de datos
CREATE DATABASE protosec_db;
CREATE USER usuario WITH PASSWORD 'contraseña_segura';
GRANT ALL PRIVILEGES ON DATABASE protosec_db TO usuario;
\q                          -- Salir
```

---

## MongoDB — Configuración Inicial

```bash
# Iniciar el servicio
sudo systemctl start mongod

# Conectar al shell de MongoDB
mongosh

# Comandos básicos
show dbs
use protosec_db
db.createCollection("usuarios")
db.usuarios.insertOne({nombre: "admin", rol: "superadmin"})
db.usuarios.find().pretty()
exit
```

---

## Redis — Uso Básico

```bash
# Iniciar el servicio
sudo systemctl start redis-server

# Conectar al cliente
redis-cli

# Comandos básicos
SET clave "valor"
GET clave
KEYS *
DEL clave
INFO server
exit
```

---

## Herramientas Gráficas

| Herramienta | Compatible con | Lanzar |
|-------------|---------------|--------|
| **DBeaver CE** | MariaDB, PostgreSQL, MongoDB, SQLite, Redis | `dbeaver` |
| **pgAdmin 4** | PostgreSQL | `pgadmin4` o navegador `http://localhost:5050` |
| **MongoDB Compass** | MongoDB | `mongodb-compass` |
| **RedisInsight** | Redis | `redisinsight` o navegador `http://localhost:8001` |

---

## Clientes CLI Avanzados

```bash
# mycli — cliente MariaDB/MySQL con autocompletado
mycli -u usuario -p contraseña -h localhost base_datos

# pgcli — cliente PostgreSQL con autocompletado
pgcli -u usuario -h localhost base_datos

# mongosh — cliente moderno de MongoDB
mongosh "mongodb://localhost:27017/base_datos"

# redis-cli — cliente oficial Redis
redis-cli -h localhost -p 6379
```

---

## Herramientas de Seguridad en Bases de Datos

| Herramienta | Descripción | Uso |
|-------------|-------------|-----|
| **sqlmap** | Detección y explotación de inyección SQL | `sqlmap -u "URL" --dbs` |
| **nosqlmap** | Ataques a bases NoSQL (MongoDB, etc.) | `python3 nosqlmap.py` |
| **mongoaudit** | Auditoría de seguridad de MongoDB | `mongoaudit` |

---

*← [Volver a la Wiki principal](Home)*