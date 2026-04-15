# Laboratorio controlado con SQL Developer sobre Oracle Database RAC en OCI

> Alcance principal: Oracle Database 19c RAC sobre OCI.  
> Excepcion: la seccion de True Cache usa Oracle Database 23ai / Oracle AI Database.

## 0. Objetivo del laboratorio

Este documento organiza un conjunto de **ejercicios de prueba controlada** para validar capacidades de continuidad, disponibilidad, operacion en linea, recuperacion y gobierno de recursos desde **SQL Developer**, usando cuando hace falta comandos de sistema (`srvctl`, `wrc`, `dbca`) ejecutados fuera del cliente.

La estructura de cada tema es la misma:

1. **Que es**  
2. **Generalidad del escenario**  
3. **Prueba controlada con detalle de comandos**  
4. **Resultados esperados**  
5. **Recursos oficiales e imagenes sugeridas**

## 1. Escenario base

### 1.1 Topologia de referencia

- CDB / DB Unique Name: `DBSDP_RAC`
- PDB principal ya confirmada: `pdb01`
- Instancia RAC 1 ya confirmada: `srvsdp`
- Instancia RAC 2 pendiente: `<RAC_INST2_PENDIENTE>`
- Servicio de aplicacion pendiente: `<APP_SVC_PENDIENTE>`
- SCAN pendiente: `<SCAN_HOST_PENDIENTE>`
- Puerto de referencia: `1521`
- Usuario de aplicacion de laboratorio: `APP_USER`
- Cliente: **SQL Developer**
- Usuario administrador: `SYS` o un usuario con privilegios equivalentes

### 1.1.1 Nota de parametrizacion

En esta version ya quedaron aterrizados `DBSDP_RAC`, `pdb01` y `srvsdp`. Los valores que siguen pendientes se mantienen como placeholders visibles para que el archivo no pierda utilidad mientras completas el inventario real del RAC en OCI.

### 1.2 Reglas de trabajo

- Conectarse por **SCAN + service name**, no por SID.
- Ejecutar ejercicios desde una PDB cuando el objeto es propio de la aplicacion.
- Separar lo que se prueba **desde SQL Developer** de lo que se ejecuta **en el host/cluster**.
- Documentar siempre: instancia, servicio, timestamp y resultado observado.

### 1.3 Consulta base de validacion

Ejecutar al inicio de cada ejercicio:

```sql
select
    sys_context('USERENV','DB_NAME')          as db_name,
    sys_context('USERENV','CON_NAME')         as con_name,
    sys_context('USERENV','SERVICE_NAME')     as service_name,
    sys_context('USERENV','INSTANCE_NAME')    as instance_name,
    sys_context('USERENV','SERVER_HOST')      as server_host,
    systimestamp                              as ts
from dual;
```

---

# 2. Online Redefinition

## 2.1 Que es

**Online Redefinition** permite cambiar atributos fisicos y logicos de una tabla **manteniendola disponible** para consultas y DML durante casi toda la operacion. En un RAC sobre OCI esto es especialmente util cuando quieres mover una tabla, agregar columnas, cambiar compresion o reorganizar almacenamiento sin pedir una ventana larga de indisponibilidad. El patron de laboratorio usa `DBMS_REDEFINITION` y te deja ver claramente tres momentos: validacion de elegibilidad, copia hacia tabla intermedia y sincronizacion/corte final.

## 2.2 Generalidad del escenario

- Conexion a la PDB `pdb01` con `APP_USER`.
- El ejercicio se ejecuta completamente desde **SQL Developer**.
- La prueba demuestra redefinition online con una tabla intermedia, DML concurrente y una sincronizacion final.
- En este entorno ya queda fijado el contexto `DBSDP_RAC` / `pdb01`; el nombre del servicio puede mantenerse en `<APP_SVC_PENDIENTE>` hasta que me pases el real.

## 2.3 Prueba controlada con detalle de comandos

### Paso 1. Crear tabla base

```sql
create table orders (
  id          number primary key,
  customer_id number,
  status      varchar2(30),
  created_at  timestamp default systimestamp,
  notes       varchar2(200)
);

insert into orders(id, customer_id, status, notes) values (1, 10, 'NEW', 'fila 1');
insert into orders(id, customer_id, status, notes) values (2, 20, 'NEW', 'fila 2');
insert into orders(id, customer_id, status, notes) values (3, 30, 'NEW', 'fila 3');
commit;
```

### Paso 2. Validar que la tabla admite redefinicion

```sql
begin
  dbms_redefinition.can_redef_table(
    uname        => 'APP_USER',
    tname        => 'ORDERS',
    options_flag => dbms_redefinition.cons_use_pk
  );
end;
/
```

### Paso 3. Crear tabla intermedia con estructura destino

```sql
create table orders_int (
  id            number primary key,
  customer_id   number,
  status        varchar2(30),
  created_at    timestamp,
  notes         varchar2(200),
  source_system varchar2(20) default 'OCI'
) tablespace users;
```

### Paso 4. Iniciar la redefinicion

```sql
begin
  dbms_redefinition.start_redef_table(
    uname        => 'APP_USER',
    orig_table   => 'ORDERS',
    int_table    => 'ORDERS_INT',
    col_mapping  => 'id id,
                     customer_id customer_id,
                     status status,
                     created_at created_at,
                     notes notes,
                     ''OCI'' source_system',
    options_flag => dbms_redefinition.cons_use_pk
  );
end;
/
```

### Paso 5. En una segunda sesion, mantener la tabla online con DML

```sql
insert into orders(id, customer_id, status, notes)
values (100, 999, 'IN_PROGRESS', 'insert durante redefinition');

update orders
set status = 'UPDATED_DURING_REDEF'
where id = 1;

commit;
```

### Paso 6. Copiar dependencias

```sql
set serveroutput on

declare
  l_num_errors pls_integer;
begin
  dbms_redefinition.copy_table_dependents(
    uname             => 'APP_USER',
    orig_table        => 'ORDERS',
    int_table         => 'ORDERS_INT',
    copy_indexes      => dbms_redefinition.cons_orig_params,
    copy_triggers     => true,
    copy_constraints  => true,
    copy_privileges   => true,
    ignore_errors     => false,
    num_errors        => l_num_errors,
    copy_statistics   => false,
    copy_mvlog        => false
  );

  dbms_output.put_line('num_errors=' || l_num_errors);
end;
/
```

### Paso 7. Sincronizar antes del corte final

```sql
begin
  dbms_redefinition.sync_interim_table(
    uname      => 'APP_USER',
    orig_table => 'ORDERS',
    int_table  => 'ORDERS_INT'
  );
end;
/
```

### Paso 8. Finalizar la redefinicion

```sql
begin
  dbms_redefinition.finish_redef_table(
    uname      => 'APP_USER',
    orig_table => 'ORDERS',
    int_table  => 'ORDERS_INT'
  );
end;
/
```

### Paso 9. Validar resultado

```sql
select column_id, column_name, data_type, data_length
from user_tab_columns
where table_name = 'ORDERS'
order by column_id;

select id, customer_id, status, source_system
from orders
order by id;
```

## 2.4 Resultados esperados

- `ORDERS` queda con la columna `SOURCE_SYSTEM`.
- Los cambios concurrentes realizados durante la redefinicion siguen presentes.
- El corte real se concentra en `FINISH_REDEF_TABLE`.

## 2.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle Help Center - `DBMS_REDEFINITION`  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_REDEFINITION.html>
- Oracle - Online Reorganization and Redefinition  
  <https://www.oracle.com/database/technologies/high-availability/online-ops.html>
- Oracle MAA Blog - Online Redefinition Internals  
  <https://blogs.oracle.com/maa/online-redef-internals>

### Imagenes / diagramas sugeridos

- Oracle Online Reorganization and Redefinition  
  <https://www.oracle.com/database/technologies/high-availability/online-ops.html>

---

# 3. Application Continuity

## 3.1 Que es

**Application Continuity (AC)** y su evolucion **Transparent Application Continuity (TAC)** permiten ocultar fallas recuperables del tier de base de datos, reestableciendo el trabajo de la aplicacion cuando hay mantenimientos planeados o fallas no planeadas. En RAC sobre OCI la pieza clave no es la instancia sino el **servicio**: el cliente entra por SCAN y el servicio se puede drenar, mover o recuperar sobre otra instancia. El laboratorio con SQL Developer no pretende certificar el replay de una aplicacion Java/UCP, pero si demuestra la movilidad del servicio y el comportamiento esperado durante un failover controlado.

## 3.2 Generalidad del escenario

- Base **Oracle Database 19c RAC en OCI**.
- La app y SQL Developer se conectan por **SCAN + service name**.
- SQL Developer sirve para validar **movilidad del servicio** y reconexion sobre RAC.
- Para validar replay transparente a nivel de aplicacion, Oracle recomienda clientes integrados como JDBC/UCP, OCI u ODP.NET.

## 3.3 Prueba controlada con detalle de comandos

### Paso 1. Crear servicio con TAC en RAC

> Este paso se ejecuta en el host del cluster como usuario `oracle`.

```bash
srvctl add service -db DBSDP_RAC   -service <APP_SVC_PENDIENTE>   -pdb pdb01   -preferred srvsdp   -available <RAC_INST2_PENDIENTE>   -failovertype AUTO   -failover_restore AUTO   -commit_outcome TRUE   -replay_init_time 600   -retention 86400   -notification TRUE   -drain_timeout 300   -stopoption IMMEDIATE   -role PRIMARY

srvctl start service -db DBSDP_RAC -service <APP_SVC_PENDIENTE>
srvctl config service -db DBSDP_RAC -service <APP_SVC_PENDIENTE>
srvctl status service -db DBSDP_RAC -service <APP_SVC_PENDIENTE>
```

### Paso 2. Conectar SQL Developer al servicio RAC

Usar estos datos:

- Host: `<SCAN_HOST_PENDIENTE>`
- Puerto: `1521`
- Service name: `<APP_SVC_PENDIENTE>`
- No usar SID
- En este entregable el nombre del servicio queda como `<APP_SVC_PENDIENTE>` y el SCAN como `<SCAN_HOST_PENDIENTE>` hasta completar el inventario real.

### Paso 3. Ver instancia actual

```sql
select
    sys_context('USERENV','SERVICE_NAME')  as service_name,
    sys_context('USERENV','INSTANCE_NAME') as instance_name,
    sys_context('USERENV','SERVER_HOST')   as server_host,
    systimestamp                           as ts
from dual;
```

### Paso 4. Tomar SID/SERIAL para monitoreo

```sql
select sid, serial#, inst_id, username, program, module
from gv$session
where audsid = sys_context('USERENV','SESSIONID');
```

### Paso 5. Relocar el servicio a la otra instancia

> Paso en host RAC.

```bash
srvctl relocate service -db DBSDP_RAC -service <APP_SVC_PENDIENTE> -oldinst srvsdp -newinst <RAC_INST2_PENDIENTE>
```

### Paso 6. Reejecutar la consulta desde SQL Developer

```sql
select
    systimestamp,
    sys_context('USERENV','SERVICE_NAME')  as service_name,
    sys_context('USERENV','INSTANCE_NAME') as instance_name,
    sys_context('USERENV','SERVER_HOST')   as server_host
from dual;
```

### Paso 7. Prueba controlada de caida de instancia (opcional)

> Ejecutar solo en laboratorio.

```bash
srvctl stop instance -db DBSDP_RAC -instance srvsdp
```

o bien:

```bash
srvctl stop instance -db DBSDP_RAC -instance srvsdp -stopoption abort
```

### Paso 8. Verificar servicio y sesiones

```sql
select name, network_name, commit_outcome, failover_method, failover_type
from dba_services
where name = '<APP_SVC_PENDIENTE>';

select inst_id, username, service_name, count(*) sessions
from gv$session
where service_name = '<APP_SVC_PENDIENTE>'
group by inst_id, username, service_name
order by inst_id;
```

## 3.4 Resultados esperados

- La sesion entra siempre por `<APP_SVC_PENDIENTE>`.
- La instancia puede cambiar de `srvsdp` a `<RAC_INST2_PENDIENTE>`.
- El usuario normalmente observa una pausa o reconexion, no un cambio de endpoint manual.

## 3.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle RAC 19c - Ensuring Application Continuity  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/racad/ensuring-application-continuity.html>
- Oracle - Application Continuity  
  <https://www.oracle.com/database/technologies/appcontinuity/>
- Oracle MAA Blog - Application Continuity for Developers  
  <https://blogs.oracle.com/maa/application-continuity-a-database-feature-for-developers>

### Imagenes / diagramas sugeridos

- Oracle - Application Continuity  
  <https://www.oracle.com/database/technologies/appcontinuity/>
- Oracle MAA PDF - Application Continuity for the Oracle Database  
  <https://www.oracle.com/technetwork/database/options/clustering/applicationcontinuity/applicationcontinuityformaa-6348196.pdf>

---

# 4. Edition-Based Redefinition

## 4.1 Que es

**Edition-Based Redefinition (EBR)** permite mantener dos versiones de objetos editionables al mismo tiempo, para hacer upgrades online del componente de base de datos de una aplicacion. La idea practica es separar sesiones viejas y nuevas por edition, no por nodo RAC. Por eso este ejercicio funciona muy bien en un RAC en OCI: ambas sesiones pueden entrar por el mismo servicio y aun asi ver implementaciones distintas de un mismo package o de una editioning view.

## 4.2 Generalidad del escenario

- Base 19c RAC en OCI.
- La edition es **por sesion**, no por nodo RAC.
- SQL Developer es suficiente para la demostracion.
- Objetos ideales para la prueba: packages, procedimientos, funciones, sinonimos y editioning views.

## 4.3 Prueba controlada con detalle de comandos

### Paso 1. Verificar si el usuario tiene editions habilitadas

```sql
select username, editions_enabled
from dba_users
where username = 'APP_USER';
```

Si hace falta:

```sql
alter user app_user enable editions;
```

### Paso 2. Ver edition actual

```sql
select sys_context('USERENV','CURRENT_EDITION_NAME') as current_edition
from dual;
```

### Paso 3. Crear package editionable base

```sql
create or replace package app_pkg as
  function get_version return varchar2;
end app_pkg;
/

create or replace package body app_pkg as
  function get_version return varchar2 is
  begin
    return 'VERSION_V1';
  end;
end app_pkg;
/
```

### Paso 4. Validar en la edition actual

```sql
select app_pkg.get_version from dual;
```

### Paso 5. Crear nueva edition

```sql
create edition v2_ed as child of ora$base;

select edition_name, parent_edition_name
from dba_editions
order by edition_name;
```

### Paso 6. Abrir dos conexiones SQL Developer

- **Sesion A**: se queda en `ORA$BASE`
- **Sesion B**: cambia a `V2_ED`

En la **Sesion B**:

```sql
alter session set edition = v2_ed;

select sys_context('USERENV','CURRENT_EDITION_NAME') as current_edition
from dual;
```

### Paso 7. Cambiar solo la logica de la nueva edition

En la **Sesion B**:

```sql
create or replace package body app_pkg as
  function get_version return varchar2 is
  begin
    return 'VERSION_V2';
  end;
end app_pkg;
/
```

### Paso 8. Comparar resultado en ambas sesiones

**Sesion A**

```sql
select sys_context('USERENV','CURRENT_EDITION_NAME') as ed,
       app_pkg.get_version as version
from dual;
```

**Sesion B**

```sql
select sys_context('USERENV','CURRENT_EDITION_NAME') as ed,
       app_pkg.get_version as version
from dual;
```

### Paso 9. Extension opcional con editioning view

```sql
create table customers_rt (
  id number primary key,
  full_name varchar2(100)
);

insert into customers_rt values (1, 'Nestor Torres');
commit;

create or replace editioning view customers as
select id, full_name
from customers_rt;
```

## 4.4 Resultados esperados

- `ORA$BASE` sigue viendo `VERSION_V1`.
- `V2_ED` ve `VERSION_V2`.
- Dos sesiones simultaneas pueden usar versiones distintas del mismo objeto.

## 4.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle 19c - Using Edition-Based Redefinition  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/editions.html>
- Oracle - Edition-Based Redefinition  
  <https://www.oracle.com/database/technologies/high-availability/ebr.html>
- Oracle Technical Deep Dive PDF  
  <https://www.oracle.com/a/tech/docs/ebr-technical-deep-dive-overview.pdf>

### Imagenes / diagramas sugeridos

- Oracle - Edition-Based Redefinition  
  <https://www.oracle.com/database/technologies/high-availability/ebr.html>
- Oracle Technical Deep Dive PDF  
  <https://www.oracle.com/a/tech/docs/ebr-technical-deep-dive-overview.pdf>

---

# 5. Flashback

## 5.1 Que es

**Oracle Flashback Technology** es un conjunto de capacidades para consultar o devolver datos y objetos a un estado anterior sin recurrir de entrada a una restauracion completa desde backup. El valor del laboratorio es diferenciar claramente los tres niveles que si puedes mostrar de forma amigable en SQL Developer: `AS OF` para investigar, `FLASHBACK TABLE` para recuperar una tabla y `TO BEFORE DROP` para rescatar objetos desde recycle bin. `FLASHBACK DATABASE` queda documentado como runbook DBA porque requiere montar la base y salir del flujo normal de cliente.

## 5.2 Generalidad del escenario

- Para SQL Developer, las pruebas mas simples son:
  - **Flashback Query**
  - **Flashback Table**
  - **Flashback Drop**
- `FLASHBACK DATABASE` se maneja como ejercicio de DBA porque requiere la base montada y no abierta.

## 5.3 Prueba controlada con detalle de comandos

### Parte A. Flashback Query

#### Paso 1. Crear tabla de laboratorio

```sql
create table orders_fb (
  id          number primary key,
  status      varchar2(30),
  amount      number,
  updated_at  timestamp default systimestamp
);

insert into orders_fb(id, status, amount) values (1, 'NEW', 100);
insert into orders_fb(id, status, amount) values (2, 'NEW', 200);
commit;
```

#### Paso 2. Guardar marca de tiempo

```sql
select systimestamp as t0 from dual;
```

#### Paso 3. Simular dano logico

```sql
update orders_fb
set status = 'CANCELLED',
    amount = amount + 50,
    updated_at = systimestamp
where id = 1;

delete from orders_fb
where id = 2;

commit;
```

#### Paso 4. Consultar el pasado

```sql
select *
from orders_fb
as of timestamp to_timestamp_tz('2026-04-14 10:15:00.123456 -05:00',
                                'YYYY-MM-DD HH24:MI:SS.FF TZH:TZM')
order by id;
```

### Parte B. Flashback Table

#### Paso 5. Habilitar row movement

```sql
alter table orders_fb enable row movement;
```

#### Paso 6. Insertar mas datos y guardar nueva marca temporal

```sql
insert into orders_fb(id, status, amount) values (3, 'LIVE', 300);
commit;

select systimestamp as t1 from dual;
```

#### Paso 7. Romper la tabla otra vez

```sql
update orders_fb
set status = 'BROKEN'
where id in (1,3);

delete from orders_fb
where id = 1;

commit;
```

#### Paso 8. Volver atras con Flashback Table

```sql
flashback table orders_fb
to timestamp to_timestamp_tz('2026-04-14 10:20:00.123456 -05:00',
                             'YYYY-MM-DD HH24:MI:SS.FF TZH:TZM');
```

#### Paso 9. Verificar

```sql
select * from orders_fb order by id;
```

### Parte C. Flashback Drop

#### Paso 10. Borrar una tabla y recuperarla

```sql
create table orders_fb_drop as
select * from orders_fb;

drop table orders_fb_drop;

flashback table orders_fb_drop to before drop;
```

### Parte D. Flashback Database (solo referencia DBA)

```sql
create restore point before_patch guarantee flashback database;
```

```sql
flashback database to restore point before_patch;
```

## 5.4 Resultados esperados

- Flashback Query muestra el estado historico sin cambiar los datos actuales.
- Flashback Table revierte la tabla al punto indicado.
- Flashback Drop recupera la tabla desde recycle bin.

## 5.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle 19c - Using Oracle Flashback Technology  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/adfns/flashback.html>
- Oracle 19c - FLASHBACK TABLE / FLASHBACK DATABASE  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/FLASHBACK-DATABASE.html>
- Oracle - Flashback Technologies  
  <https://www.oracle.com/database/technologies/flashback/>

### Imagenes / diagramas sugeridos

- Oracle - Flashback Technologies  
  <https://www.oracle.com/database/technologies/flashback/>
- Oracle 19c Backup and Recovery Guide  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/bradv/rman-performing-flashback-dbpitr.html>

---

# 6. Resource Management

## 6.1 Que es

**Oracle Database Resource Manager** reparte recursos entre cargas que compiten entre si dentro de la base, usando consumer groups, resource plans y plan directives. En RAC sobre OCI conviene probar primero un caso que se vea facil: limitar sesiones activas y observar cola, en vez de intentar demostrar CPU shares cuando la maquina no esta saturada. Por eso el taller usa `ACTIVE_SESS_POOL` y `QUEUEING`, que en SQL Developer se observan de forma mucho mas clara.

## 6.2 Generalidad del escenario

- Base 19c RAC en OCI.
- SQL Developer se usa con una sesion DBA y dos sesiones de `APP_USER`.
- La demostracion mas determinista no es CPU share puro, sino **active session pool + queue**.

## 6.3 Prueba controlada con detalle de comandos

### Paso 1. Crear grupos y plan

```sql
begin
  dbms_resource_manager.create_pending_area;

  dbms_resource_manager.create_consumer_group(
    consumer_group => 'LAB_OLTP_CG',
    comment        => 'Grupo de mayor prioridad'
  );

  dbms_resource_manager.create_consumer_group(
    consumer_group => 'LAB_BATCH_CG',
    comment        => 'Grupo de menor prioridad con cola'
  );

  dbms_resource_manager.create_plan(
    plan    => 'LAB_RSRC_PLAN',
    comment => 'Plan de laboratorio para Resource Manager'
  );

  dbms_resource_manager.create_plan_directive(
    plan             => 'LAB_RSRC_PLAN',
    group_or_subplan => 'LAB_OLTP_CG',
    comment          => 'Alta prioridad',
    mgmt_p1          => 75
  );

  dbms_resource_manager.create_plan_directive(
    plan                => 'LAB_RSRC_PLAN',
    group_or_subplan    => 'LAB_BATCH_CG',
    comment             => 'Baja prioridad con cola',
    mgmt_p1             => 20,
    active_sess_pool_p1 => 1,
    queueing_p1         => 15
  );

  dbms_resource_manager.create_plan_directive(
    plan             => 'LAB_RSRC_PLAN',
    group_or_subplan => 'OTHER_GROUPS',
    comment          => 'Directiva obligatoria',
    mgmt_p1          => 5
  );

  dbms_resource_manager.validate_pending_area;
  dbms_resource_manager.submit_pending_area;
end;
/
```

### Paso 2. Activar el plan

```sql
alter system set resource_manager_plan = 'LAB_RSRC_PLAN';

select value
from v$parameter
where name = 'resource_manager_plan';
```

### Paso 3. Dar permisos de cambio al usuario

```sql
begin
  dbms_resource_manager_privs.grant_switch_consumer_group(
    grantee_name   => 'APP_USER',
    consumer_group => 'LAB_OLTP_CG',
    grant_option   => false
  );

  dbms_resource_manager_privs.grant_switch_consumer_group(
    grantee_name   => 'APP_USER',
    consumer_group => 'LAB_BATCH_CG',
    grant_option   => false
  );
end;
/
```

### Paso 4. Abrir dos sesiones de APP_USER y verificar grupo actual

```sql
select
  s.sid,
  s.serial#,
  r.current_consumer_group,
  r.state,
  r.queued_time,
  r.cpu_wait_time
from v$session s
join v$rsrc_session_info r
  on r.sid = s.sid
where s.audsid = sys_context('USERENV','SESSIONID');
```

### Paso 5. Mover ambas sesiones al grupo con cola

```sql
set serveroutput on

declare
  l_old_group varchar2(128);
begin
  dbms_session.switch_current_consumer_group(
    'LAB_BATCH_CG',
    l_old_group,
    false
  );
  dbms_output.put_line('OLD GROUP = ' || l_old_group);
end;
/
```

### Paso 6. En la sesion A, ocupar el unico cupo activo

```sql
declare
  l_end_ts timestamp := systimestamp + interval '60' second;
begin
  while systimestamp < l_end_ts loop
    null;
  end loop;
end;
/
```

### Paso 7. En la sesion B, lanzar una llamada simple

```sql
select count(*) from dual;
```

### Paso 8. Monitorear cola y estado desde la sesion DBA

```sql
select
  name,
  active_sessions,
  queue_length,
  consumed_cpu_time,
  cpu_wait_time
from v$rsrc_consumer_group
where name in ('LAB_OLTP_CG', 'LAB_BATCH_CG');
```

```sql
select
  s.sid,
  s.serial#,
  s.username,
  r.current_consumer_group,
  r.state,
  r.queued_time,
  r.cpu_wait_time
from v$session s
join v$rsrc_session_info r
  on r.sid = s.sid
where s.username = 'APP_USER'
order by s.sid;
```

## 6.4 Resultados esperados

- Una sesion de `LAB_BATCH_CG` queda activa.
- La otra entra en cola o acumula `QUEUED_TIME`.
- Si no se libera el cupo, la llamada excede `QUEUEING_P1`.

## 6.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle 19c - Managing Resources with Oracle Database Resource Manager  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-resources-with-oracle-database-resource-manager.html>
- Oracle 19c - Using Oracle Resource Manager for PDBs  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/using-oracle-resource-manager-for-pdbs-with-sql-plus.html>
- Oracle OBE - Resource Management  
  <https://docs.oracle.com/en/database/oracle/oracle-database/tutorial-resource-management/index.html?opt-release-19c=>

### Imagenes / diagramas sugeridos

- Oracle OBE - Resource Management  
  <https://docs.oracle.com/en/database/oracle/oracle-database/tutorial-resource-management/index.html?opt-release-19c=>

---

# 7. True Cache

## 7.1 Que es

**Oracle True Cache** es una cache **in-memory, consistente y gestionada automaticamente** para Oracle AI Database. Para este material la idea es mantener la perspectiva RAC en OCI: el primario puede seguir siendo un RAC y True Cache se convierte en la capa de lectura especializada. El ejercicio esta escrito como validacion funcional desde SQL Developer, dejando claro que esta seccion aplica cuando tengas un entorno 23ai disponible.

## 7.2 Generalidad del escenario

- Esta seccion asume **Oracle Database 23ai / Oracle AI Database**.
- Se puede desplegar sobre **OCI Base Database Service**.
- En entornos RAC, el primario puede seguir siendo un RAC y True Cache actuar como replica/capa de lectura.
- SQL Developer se usa para validar conectividad, consistencia, estadisticas y comportamiento read-only.

## 7.3 Prueba controlada con detalle de comandos

### Precondicion

True Cache ya debe estar configurado con DBCA o manualmente. Usar, por ejemplo:

- Servicio primario: `SALES`
- Servicio True Cache: `SALES_TC`

### Paso 1. Validar estado en el primario

```sql
select db_unique_name, database_role, open_mode
from v$database;
```

```sql
select *
from v$true_cache;
```

```sql
select name, true_cache_service
from v$active_services
where name = 'SALES';
```

### Paso 2. Crear datos de prueba en el primario

```sql
create table tc_orders (
  id         number primary key,
  status     varchar2(30),
  created_at timestamp default systimestamp
);

insert into tc_orders(id, status) values (1, 'NEW');
insert into tc_orders(id, status) values (2, 'NEW');
commit;
```

### Paso 3. Abrir una conexion SQL Developer al servicio de True Cache

Conectar al servicio `SALES_TC`.

### Paso 4. Validar True Cache desde la cache

```sql
select * from v$true_cache;
```

```sql
select * from v$true_cache_stat;
```

### Paso 5. Leer datos desde True Cache

```sql
select * from tc_orders order by id;
```

### Paso 6. Cambiar datos en el primario y volver a leer desde True Cache

En el primario:

```sql
update tc_orders
set status = 'PAID'
where id = 1;

insert into tc_orders(id, status) values (3, 'NEW_TC');
commit;
```

En la sesion conectada a `SALES_TC`:

```sql
select * from tc_orders order by id;
select * from v$true_cache_stat;
```

### Paso 7. Verificar que el servicio de True Cache es read-only

```sql
insert into tc_orders(id, status) values (99, 'SHOULD_FAIL');
```

## 7.4 Resultados esperados

- La lectura se puede hacer desde el servicio de True Cache.
- `V$TRUE_CACHE` y `V$TRUE_CACHE_STAT` muestran la relacion y salud del entorno.
- El DML directo sobre el servicio de True Cache debe fallar al ser read-only.

## 7.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle True Cache - Overview  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/odbtc/overview-oracle-true-cache.html>
- Oracle Learn - Implement Oracle True Cache Service with Oracle Database 23ai  
  <https://docs.oracle.com/en/learn/oracle-23ai-truecache/index.html>
- OCI Base Database Service - Oracle True Cache  
  <https://docs.oracle.com/en-us/iaas/base-database/doc/oracle-true-cache.html>

### Imagenes / diagramas sugeridos

- Oracle True Cache Technical Architecture  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/tciad/tc_genarch.html>
- True Cache General Architecture  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/tciad/tc_app.html>

---

# 8. Real Application Testing

## 8.1 Que es

**Real Application Testing (RAT)** agrupa principalmente **SQL Performance Analyzer (SPA)** y **Database Replay**.  
Para un laboratorio guiado con SQL Developer, la forma mas manejable es usar **SPA**. Eso te permite capturar SQL reales, compararlos antes y despues de un cambio y generar un reporte que sirva como evidencia tecnica. `Database Replay` tambien aparece como extension, pero lo dejo separado porque ya implica `wrc`, directorios de captura y un runbook mas operativo.

## 8.2 Generalidad del escenario

- Base 19c de pruebas.
- Usuario con privilegio `ADVISOR`.
- La demostracion propuesta usa **SPA** con un **SQL Tuning Set (STS)** capturado desde el cursor cache.
- `Database Replay` queda como extension opcional porque requiere cliente `wrc`.

## 8.3 Prueba controlada con detalle de comandos

### Paso 1. Preparar una tabla y generar carga SQL

```sql
create table rat_test (
  id      number primary key,
  amount  number,
  status  varchar2(20)
);

begin
  for i in 1..1000 loop
    insert into rat_test(id, amount, status)
    values (i, mod(i, 50), case when mod(i,2)=0 then 'OPEN' else 'CLOSED' end);
  end loop;
  commit;
end;
/
```

En una segunda sesion, ejecutar varias veces:

```sql
select count(*) from rat_test where status = 'OPEN';
select sum(amount) from rat_test where amount between 10 and 20;
select * from rat_test where id = 500;
```

### Paso 2. Crear SQL Tuning Set

```sql
begin
  dbms_sqltune.create_sqlset(
    sqlset_name  => 'STS_RAT_LAB',
    description  => 'Workload para laboratorio RAT'
  );
end;
/
```

### Paso 3. Capturar cursor cache en el STS

```sql
begin
  dbms_sqltune.capture_cursor_cache_sqlset(
    sqlset_name     => 'STS_RAT_LAB',
    time_limit      => 60,
    repeat_interval => 10,
    basic_filter    => q'[parsing_schema_name = 'APP_USER']'
  );
end;
/
```

### Paso 4. Crear tarea SPA

```sql
variable tname varchar2(64)

begin
  :tname := dbms_sqlpa.create_analysis_task(
    sqlset_name  => 'STS_RAT_LAB',
    task_name    => 'SPA_RAT_LAB',
    description  => 'Analisis SPA para laboratorio controlado'
  );
end;
/

print tname
```

### Paso 5. Ejecutar trial pre-change

```sql
begin
  dbms_sqlpa.execute_analysis_task(
    task_name      => 'SPA_RAT_LAB',
    execution_type => 'test execute',
    execution_name => 'before_change'
  );
end;
/
```

### Paso 6. Aplicar un cambio de entorno

```sql
create index rat_test_status_ix on rat_test(status);
```

### Paso 7. Ejecutar trial post-change

```sql
begin
  dbms_sqlpa.execute_analysis_task(
    task_name      => 'SPA_RAT_LAB',
    execution_type => 'test execute',
    execution_name => 'after_change'
  );
end;
/
```

### Paso 8. Comparar ambos trials

```sql
begin
  dbms_sqlpa.execute_analysis_task(
    task_name        => 'SPA_RAT_LAB',
    execution_type   => 'compare performance',
    execution_name   => 'compare_1',
    execution_params => dbms_advisor.arglist(
      'execution_name1', 'before_change',
      'execution_name2', 'after_change',
      'comparison_metric', 'elapsed_time'
    )
  );
end;
/
```

### Paso 9. Emitir reporte

```sql
set long 1000000
set longchunksize 1000000
set pagesize 0
set linesize 200

select dbms_sqlpa.report_analysis_task(
         'SPA_RAT_LAB',
         'TEXT',
         'TYPICAL',
         'SUMMARY',
         null,
         100,
         'compare_1') as report
from dual;
```

### Paso 10. Extension opcional con Database Replay

> Fuera de SQL Developer, para laboratorio avanzado:

```sql
exec dbms_workload_capture.start_capture(name => 'RAT_CAPTURE', dir => 'RAT_DIR');
exec dbms_workload_capture.finish_capture;
```

Luego, en el host del replay client:

```bash
wrc system/password mode=replay
```

## 8.4 Resultados esperados

- El STS queda capturado con SQL relevante.
- SPA compara `before_change` vs `after_change`.
- El reporte muestra mejoras, cambios o regresiones.

## 8.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle Database Testing Guide 19c  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/ratug/index.html>
- Oracle 19c - SQL Performance Analyzer  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/ratug/sql-performance-analyzer.html>
- Oracle 19c - DBMS_SQLPA  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_SQLPA.html>

### Imagenes / diagramas sugeridos

- Oracle - Real Application Testing Data Sheet  
  <https://www.oracle.com/a/otn/docs/enterprise-manager/ds-19c-oracle-real-application-testing.pdf>
- Oracle - Real Application Testing Overview  
  <https://www.oracle.com/a/otn/docs/enterprise-manager/wp-19c-rat-em.pdf>
