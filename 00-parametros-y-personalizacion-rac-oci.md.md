# Parametros y personalizacion para RAC en OCI

Este archivo deja el laboratorio preparado para que, cuando completes los datos reales del entorno, podamos reemplazar nombres sin tocar la logica del taller.

## 1. Estado actual de parametrizacion

### 1.1 Valores confirmados

| Parametro | Valor confirmado |
|---|---|
| `DB_UNIQUE_NAME` | `DBSDP_RAC` |
| `PDB_NAME` | `pdb01` |
| `RAC_INST1` | `srvsdp` |

### 1.2 Valores aun pendientes

| Parametro | Valor pendiente |
|---|---|
| `DB_NAME` | `<DB_NAME_PENDIENTE>` |
| `APP_SVC` | `<APP_SVC_PENDIENTE>` |
| `OLTP_SVC` | `<OLTP_SVC_PENDIENTE>` |
| `BATCH_SVC` | `<BATCH_SVC_PENDIENTE>` |
| `SCAN_HOST` | `<SCAN_HOST_PENDIENTE>` |
| `DB_PORT` | `1521` |
| `DB_HOST1` | `<DB_HOST1_PENDIENTE>` |
| `DB_HOST2` | `<DB_HOST2_PENDIENTE>` |
| `RAC_INST2` | `<RAC_INST2_PENDIENTE>` |
| `GRID_HOME` | `<GRID_HOME_PENDIENTE>` |
| `ORACLE_HOME` | `<ORACLE_HOME_PENDIENTE>` |
| `TNS_ADMIN` | `<TNS_ADMIN_PENDIENTE>` |
| `TRUECACHE_HOST` | `<TRUECACHE_HOST_PENDIENTE>` |
| `TRUECACHE_SVC` | `<TRUECACHE_SVC_PENDIENTE>` |
| `CAPTURE_DIR` | `<CAPTURE_DIR_PENDIENTE>` |
| `REPLAY_DIR` | `<REPLAY_DIR_PENDIENTE>` |

## 2. Topologia objetivo

```mermaid
flowchart TB
    C[Cliente SQL Developer / App] --> SCAN[<SCAN_HOST_PENDIENTE>:1521 / <APP_SVC_PENDIENTE>]
    SCAN --> N1[<DB_HOST1_PENDIENTE> / srvsdp]
    SCAN --> N2[<DB_HOST2_PENDIENTE> / <RAC_INST2_PENDIENTE>]
    N1 --> CDB[DBSDP_RAC / CDB]
    N2 --> CDB
    CDB --> PDB[pdb01]
```

## 3. Matriz de placeholders

| Placeholder | Que representa | Valor actual |
|---|---|---|
| `<DB_UNIQUE_NAME>` | DB Unique Name del RAC | `DBSDP_RAC` |
| `<DB_NAME>` | DB_NAME logico | `<DB_NAME_PENDIENTE>` |
| `<PDB_NAME>` | PDB de la app | `pdb01` |
| `<APP_SVC>` | servicio principal de la aplicacion | `<APP_SVC_PENDIENTE>` |
| `<OLTP_SVC>` | servicio de tipo OLTP | `<OLTP_SVC_PENDIENTE>` |
| `<BATCH_SVC>` | servicio de tipo batch/reporting | `<BATCH_SVC_PENDIENTE>` |
| `<SCAN_HOST>` | SCAN o SCAN VIP | `<SCAN_HOST_PENDIENTE>` |
| `<DB_PORT>` | puerto listener | `1521` |
| `<DB_HOST1>` | nodo 1 del RAC | `<DB_HOST1_PENDIENTE>` |
| `<DB_HOST2>` | nodo 2 del RAC | `<DB_HOST2_PENDIENTE>` |
| `<RAC_INST1>` | nombre de instancia 1 | `srvsdp` |
| `<RAC_INST2>` | nombre de instancia 2 | `<RAC_INST2_PENDIENTE>` |
| `<APP_USER>` | usuario de laboratorio | `APP_USER` |
| `<SYS_USER>` | usuario administrador | `SYS` |
| `<GRID_HOME>` | Grid Infrastructure home | `<GRID_HOME_PENDIENTE>` |
| `<ORACLE_HOME>` | Oracle Database home | `<ORACLE_HOME_PENDIENTE>` |
| `<TNS_ADMIN>` | ubicacion opcional de tnsnames/sqlnet | `<TNS_ADMIN_PENDIENTE>` |
| `<TRUECACHE_HOST>` | host del servicio True Cache | `<TRUECACHE_HOST_PENDIENTE>` |
| `<TRUECACHE_SVC>` | servicio True Cache | `<TRUECACHE_SVC_PENDIENTE>` |
| `<CAPTURE_DIR>` | directorio para RAT capture | `<CAPTURE_DIR_PENDIENTE>` |
| `<REPLAY_DIR>` | directorio para RAT replay | `<REPLAY_DIR_PENDIENTE>` |

## 4. Contextos de ejecucion

| Contexto | Donde corre | Comandos tipicos |
|---|---|---|
| SQL Developer | Cliente o jump host | SQL, PL/SQL, validaciones funcionales |
| Host RAC (usuario `oracle`) | Nodo de base | `srvctl`, `sqlplus`, `rman`, `dbca` |
| Host Grid (si aplica) | Nodo de cluster | listeners, SCAN, servicios, cluster |
| Cliente Replay | Host de prueba | `wrc`, replay client |
| Host True Cache | Nodo 23ai | configuracion y validacion de True Cache |

## 5. Plantilla de variables de shell

> Usa esta plantilla en el nodo donde vayas a ejecutar comandos operativos.

```bash
export DB_UNIQUE_NAME=DBSDP_RAC
export DB_NAME=<DB_NAME_PENDIENTE>
export PDB_NAME=pdb01
export APP_SVC=<APP_SVC_PENDIENTE>
export OLTP_SVC=<OLTP_SVC_PENDIENTE>
export BATCH_SVC=<BATCH_SVC_PENDIENTE>
export SCAN_HOST=<SCAN_HOST_PENDIENTE>
export DB_PORT=1521
export DB_HOST1=<DB_HOST1_PENDIENTE>
export DB_HOST2=<DB_HOST2_PENDIENTE>
export RAC_INST1=srvsdp
export RAC_INST2=<RAC_INST2_PENDIENTE>
export GRID_HOME=<GRID_HOME_PENDIENTE>
export ORACLE_HOME=<ORACLE_HOME_PENDIENTE>
export TNS_ADMIN=<TNS_ADMIN_PENDIENTE>
export PATH=${GRID_HOME}/bin:${ORACLE_HOME}/bin:${PATH}
```

## 6. Plantillas de conexion

### 6.1 SQL Developer

- Host: `<SCAN_HOST_PENDIENTE>`
- Port: `1521`
- Service name: `<APP_SVC_PENDIENTE>`
- Nunca usar SID en los laboratorios de RAC.

### 6.2 JDBC Easy Connect

```text
jdbc:oracle:thin:@<SCAN_HOST_PENDIENTE>:1521/<APP_SVC_PENDIENTE>
```

### 6.3 Descriptor mas explicito

```text
(DESCRIPTION=
  (CONNECT_TIMEOUT=90)
  (RETRY_COUNT=20)
  (RETRY_DELAY=3)
  (TRANSPORT_CONNECT_TIMEOUT=3)
  (ADDRESS=(PROTOCOL=TCP)(HOST=<SCAN_HOST_PENDIENTE>)(PORT=1521))
  (CONNECT_DATA=(SERVICE_NAME=<APP_SVC_PENDIENTE>))
)
```

## 7. Regla de reemplazo rapida

Cuando me pases el resto del entorno real, la sustitucion se hace en este orden:

1. `<APP_SVC_PENDIENTE>`
2. `<SCAN_HOST_PENDIENTE>`
3. `<RAC_INST2_PENDIENTE>`
4. `<DB_HOST1_PENDIENTE>` y `<DB_HOST2_PENDIENTE>`
5. `<ORACLE_HOME_PENDIENTE>` y `<GRID_HOME_PENDIENTE>`
6. `<DB_NAME_PENDIENTE>`
7. directorios de RAT y True Cache

## 8. Validacion base del entorno

### 8.1 Desde SQL Developer

```sql
select
    sys_context('USERENV','DB_NAME')       as db_name,
    sys_context('USERENV','CON_NAME')      as con_name,
    sys_context('USERENV','SERVICE_NAME')  as service_name,
    sys_context('USERENV','INSTANCE_NAME') as instance_name,
    sys_context('USERENV','SERVER_HOST')   as server_host,
    systimestamp                           as ts
from dual;
```

### 8.2 Desde el nodo RAC

```bash
echo "DB_UNIQUE_NAME=${DB_UNIQUE_NAME}"
echo "PDB_NAME=${PDB_NAME}"
echo "RAC_INST1=${RAC_INST1}"
echo "RAC_INST2=${RAC_INST2}"
echo "ORACLE_HOME=${ORACLE_HOME}"
echo "GRID_HOME=${GRID_HOME}"
srvctl status database -db "${DB_UNIQUE_NAME}"
srvctl status service  -db "${DB_UNIQUE_NAME}"
```

## 9. Ficha operativa minima por laboratorio

Antes de ejecutar cada taller, completa esta ficha:

- base objetivo
- PDB objetivo
- servicio usado
- instancia de entrada
- usuario
- si el paso corre en SQL Developer o en host RAC
- resultado observado
- si hubo rollback / limpieza posterior
