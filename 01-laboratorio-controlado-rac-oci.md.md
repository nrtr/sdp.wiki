# Laboratorio controlado con SQL Developer: JSON Duality, JSON Schema y Multitenant

> Alcance principal: Oracle AI Database 23ai para JSON / Relational Duality y JSON Schema.  
> Las secciones de Multitenant y Refreshable PDBs aplican a 19c/23, segun tu entorno.

## 0. Objetivo del documento

Este documento organiza ejercicios guiados para:

1. **JSON / Relational Duality**
2. **JSON Schema**
3. **Refreshable PDBs as replicas**
4. **Ejercicios generales de multitenant**

La logica de cada ejercicio es la misma:

- que es
- generalidad del escenario
- prueba controlada con detalle de comandos
- resultados esperados
- recursos oficiales e imagenes sugeridas

## 1. Escenario base

- CDB / RAC de referencia para tu entorno OCI: `DBSDP_RAC`
- PDB funcional ya confirmada para ejercicios multitenant: `pdb01`
- PDB replica propuesta para refreshable clone: `pdb01_rep`
- PDB 23ai pendiente para JSON Duality / JSON Schema si `DBSDP_RAC` sigue en 19c: `<PDB23AI_PENDIENTE>`
- Usuario de desarrollo: `APP_USER`
- Usuario DBA: `SYS`
- Herramienta: **SQL Developer**

---

# 2. JSON / Relational Duality

## 2.1 Que es

**JSON / Relational Duality** permite exponer los mismos datos subyacentes tanto como **tablas relacionales** como **documentos JSON**, sin duplicarlos fisicamente. Para laboratorio conviene pensarla como una capa que deja convivir el mundo document-oriented y el relacional sobre las mismas tablas. Si tu RAC objetivo aun esta en 19c, conserva este bloque listo para ejecutarlo en una PDB 23ai paralela sin tocar el resto del repositorio.

## 2.2 Generalidad del escenario

- Conexion a una PDB 23ai.
- El objetivo del laboratorio es demostrar la **dualidad** entre filas relacionales y una vista JSON.
- Para la prueba controlada no es obligatorio hacer DML sobre la duality view; alcanza con crearla y validar que refleja la estructura relacional.

## 2.3 Prueba controlada con detalle de comandos

### Paso 1. Crear tablas base

```sql
create table dept_dv_t (
  dept_id   number primary key,
  dept_name varchar2(100) not null
);

create table emp_dv_t (
  emp_id    number primary key,
  dept_id   number not null,
  emp_name  varchar2(100) not null,
  job       varchar2(50),
  constraint emp_dv_t_fk1 foreign key (dept_id) references dept_dv_t(dept_id)
);
```

### Paso 2. Cargar datos relacionales

```sql
insert into dept_dv_t values (10, 'VENTAS');
insert into dept_dv_t values (20, 'OPERACIONES');

insert into emp_dv_t values (100, 10, 'ANA', 'REP');
insert into emp_dv_t values (101, 10, 'LUIS', 'SR_REP');
insert into emp_dv_t values (200, 20, 'MARIO', 'OPS');
commit;
```

### Paso 3. Crear la duality view

```sql
create or replace json relational duality view dept_dv as
select json {
  '_id'      : d.dept_id,
  'deptName' : d.dept_name,
  'employees': (
    select json_arrayagg(
      json {
        '_id' : e.emp_id,
        'name': e.emp_name,
        'job' : e.job
      }
    )
    from emp_dv_t e with insert update delete
    where e.dept_id = d.dept_id
  )
}
from dept_dv_t d with insert update delete;
```

### Paso 4. Consultar la vista duality

```sql
select json_serialize(data pretty)
from dept_dv;
```

### Paso 5. Cambiar datos relacionales y volver a consultar JSON

```sql
update emp_dv_t
set job = 'OPS_LEAD'
where emp_id = 200;
commit;

select json_serialize(data pretty)
from dept_dv;
```

### Paso 6. Consultar metadatos de duality views

```sql
select owner, duality_view_name
from all_json_duality_views
where owner = 'APP_USER';
```

## 2.4 Resultados esperados

- La salida JSON refleja la jerarquia `departamento -> empleados`.
- Un cambio relacional se ve inmediatamente a traves de la duality view.
- El equipo puede usar el mismo dato con modelo relacional o documental.

## 2.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle JSON-Relational Duality Developer's Guide  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/jsnvu/>
- Oracle - JSON Relational Duality  
  <https://www.oracle.com/database/json-relational-duality/>
- SQL Reference - CREATE JSON RELATIONAL DUALITY VIEW  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/create-json-relational-duality-view.html>

### Imagenes / diagramas sugeridos

- Oracle - JSON Relational Duality  
  <https://www.oracle.com/database/json-relational-duality/>
- Overview of JSON-Relational Duality Views  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/jsnvu/overview-json-relational-duality-views.html>

---

# 3. JSON Schema

## 3.1 Que es

**JSON Schema** permite definir la forma y tipos esperados de documentos JSON, y validar datos **en linea** o mediante **check constraints**.

## 3.2 Generalidad del escenario

- Conexion a PDB 23ai.
- Ejercicio totalmente realizable desde SQL Developer.
- Se usara una tabla con columna `JSON` y una validacion tanto explicita como declarativa.

## 3.3 Prueba controlada con detalle de comandos

### Paso 1. Crear tabla JSON con check constraint

```sql
create table orders_json (
  id   number generated always as identity primary key,
  doc  json,
  constraint orders_json_ck
    check (
      doc is json validate q'~{
        "type": "object",
        "required": ["orderId", "customer", "amount"],
        "properties": {
          "orderId":  {"type": "integer"},
          "customer": {"type": "string"},
          "amount":   {"type": "number"}
        }
      }~'
    )
);
```

### Paso 2. Insertar documento valido

```sql
insert into orders_json(doc)
values (
  json('{"orderId": 1001, "customer": "Nestor", "amount": 250.75}')
);
commit;
```

### Paso 3. Intentar insertar documento invalido

```sql
insert into orders_json(doc)
values (
  json('{"orderId": "BAD", "customer": 999, "amount": "NOPE"}')
);
```

### Paso 4. Validar manualmente con DBMS_JSON_SCHEMA

```sql
select dbms_json_schema.validate_report(
         '{"orderId": 1002, "customer": "Laura", "amount": 99.90}',
         '{
            "type":"object",
            "required":["orderId","customer","amount"],
            "properties":{
              "orderId":{"type":"integer"},
              "customer":{"type":"string"},
              "amount":{"type":"number"}
            }
          }'
       ) as validation_report
from dual;
```

### Paso 5. Consultar los documentos validos

```sql
select id, json_serialize(doc pretty)
from orders_json
order by id;
```

## 3.4 Resultados esperados

- El documento valido se inserta correctamente.
- El invalido falla por la restriccion.
- `DBMS_JSON_SCHEMA.VALIDATE_REPORT` devuelve un diagnostico util para laboratorio.

## 3.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle JSON Developer's Guide - JSON Schema  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/adjsn/json-schema.html>
- Oracle 23 - DBMS_JSON_SCHEMA  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/arpls/DBMS_JSON_SCHEMA.html>
- Oracle 23 - IS JSON / VALIDATE  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/adjsn/conditions-is-json-and-is-not-json.html>

### Imagenes / diagramas sugeridos

- Oracle JSON Developer's Guide (TOC y figuras)  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/adjsn/toc.htm>
- Oracle JSON Data Guide  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/adjsn/json-data-guide.html>

---

# 4. Refreshable PDBs as replicas

## 4.1 Que es

Un **refreshable PDB** es un clon PDB que se mantiene actualizado desde un PDB origen. Sirve como replica ligera para testing, reporting, transicion y, en 19c, permite incluso **switchover** entre origen y clon refreshable.

## 4.2 Generalidad del escenario

- Dos CDBs o dos sistemas multitenant conectados por database link.
- El origen debe estar en **ARCHIVELOG** y **local undo mode**.
- El refreshable PDB debe mantenerse **cerrado** o **read-only** para refrescarse.
- El ejercicio se puede lanzar desde SQL Developer conectado como `SYS` a la raiz del CDB.

## 4.3 Prueba controlada con detalle de comandos

### Paso 1. Verificar estado del CDB y del PDB origen

```sql
select sys_context('USERENV','CON_NAME') as con_name from dual;

select db_unique_name, log_mode
from v$database;

select name, open_mode
from v$pdbs;
```

### Paso 2. Crear usuario comun para el enlace si hace falta

```sql
create user c##clone identified by "Password1#" container=all;
grant create session, create pluggable database to c##clone container=all;
```

### Paso 3. Crear database link desde el CDB destino hacia el PDB origen

```sql
create database link pdb01_link
connect to c##clone identified by "Password1#"
using 'pdb01_tns';
```

### Paso 4. Crear refreshable clone PDB

```sql
create pluggable database pdb01_rep
from pdb01@pdb01_link
refresh mode every 60 minutes;
```

### Paso 5. Abrir el clon en read-only

```sql
alter pluggable database pdb01_rep open read only;

select name, open_mode
from v$pdbs
where name = 'pdb01_rep';
```

### Paso 6. Hacer cambios en el PDB origen

Conectado al origen:

```sql
create table rep_test (
  id number primary key,
  note varchar2(100)
);

insert into rep_test values (1, 'row from source pdb');
commit;
```

### Paso 7. Refrescar manualmente el clon

En el destino:

```sql
alter pluggable database pdb01_rep close immediate;
alter pluggable database pdb01_rep refresh;
alter pluggable database pdb01_rep open read only;
```

### Paso 8. Verificar que el clon ve los cambios

```sql
alter session set container = pdb01_rep;
select * from rep_test;
```

### Paso 9. Extension opcional: switchover

> Seguir el laboratorio Oracle Learn cuando se necesite una practica de cambio de roles entre source y refreshable PDB.

## 4.4 Resultados esperados

- `pdb01_rep` se crea como clon refreshable.
- El clon solo puede refrescarse en cerrado o read-only.
- Tras el refresh, el clon refleja los cambios del origen.

## 4.5 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle 19c - Cloning a PDB / Refreshable Clone PDBs  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/cloning-a-pdb.html>
- Oracle Learn - Perform a Switchover to a Refreshable Pluggable Database  
  <https://docs.oracle.com/en/learn/pdb-clone-refresh-switchover/index.html>
- Oracle Multitenant Administrator's Guide  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/index.html>

### Imagenes / diagramas sugeridos

- Oracle Learn - Refreshable PDB Switchover  
  <https://docs.oracle.com/en/learn/pdb-clone-refresh-switchover/index.html>
- Oracle 19c - Cloning a PDB  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/cloning-a-pdb.html>

---

# 5. Ejercicios generales de multitenant

## 5.1 Que es

La arquitectura **multitenant** organiza una base en un **CDB** con cero, una o muchas **PDBs**, permitiendo consolidacion, aislamiento y operaciones de ciclo de vida por contenedor.

## 5.2 Generalidad del escenario

- Conexion SQL Developer como `SYS` a la raiz del CDB.
- Una o mas PDBs de laboratorio (`pdb01`, `<PDB2_PENDIENTE>`).
- Se proponen mini-ejercicios independientes y cortos.

## 5.3 Ejercicio A - Inventario de contenedores y servicios

```sql
select sys_context('USERENV','CON_NAME') as con_name from dual;

select con_id, name, open_mode, restricted
from v$pdbs
order by con_id;

select name, network_name
from cdb_services
order by name;
```

## 5.4 Ejercicio B - Usuario comun vs usuario local

### Crear usuario comun

```sql
create user c##lab_common identified by "Password1#" container=all;
grant create session to c##lab_common container=all;
```

### Crear usuario local dentro de una PDB

```sql
alter session set container = pdb01;

create user app_local identified by "Password1#";
grant create session, create table to app_local;
```

### Validar donde existe cada usuario

```sql
select username, common
from cdb_users
where username in ('C##LAB_COMMON', 'APP_LOCAL')
order by username;
```

## 5.5 Ejercicio C - Clonado local de PDB para pruebas

```sql
alter session set container = cdb$root;

create pluggable database <PDB2_PENDIENTE> from pdb01;

alter pluggable database <PDB2_PENDIENTE> open read write;

select name, open_mode
from v$pdbs
where name in ('pdb01', '<PDB2_PENDIENTE>');
```

## 5.6 Ejercicio D - Cambio de contenedor y visibilidad de objetos

En `pdb01`:

```sql
alter session set container = pdb01;

create table mt_demo (
  id number primary key,
  note varchar2(50)
);

insert into mt_demo values (1, 'solo en pdb01');
commit;
```

En `<PDB2_PENDIENTE>`:

```sql
alter session set container = <PDB2_PENDIENTE>;
select * from mt_demo;
```

## 5.7 Resultados esperados

- Se distinguen CDB root y PDBs.
- Un usuario comun no es igual a un usuario local.
- Los objetos creados en una PDB no son visibles automaticamente en otra.

## 5.8 Recursos oficiales e imagenes sugeridas

### Recursos

- Oracle 19c - Introduction to the Multitenant Architecture  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/introduction-to-the-multitenant-architecture.html>
- Oracle 19c - Multitenant Administrator's Guide  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/index.html>
- Oracle 19c PDF - Multitenant Administrator's Guide  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/multitenant-administrators-guide.pdf>

### Imagenes / diagramas sugeridos

- Oracle 19c - Multitenant Architecture  
  <https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/multitenant-architecture.html>
- Oracle Learn - Refreshable PDB Switchover  
  <https://docs.oracle.com/en/learn/pdb-clone-refresh-switchover/index.html>
