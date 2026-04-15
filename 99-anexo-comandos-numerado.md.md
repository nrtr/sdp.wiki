# Anexo de comandos numerado

> Este anexo ya viene parcialmente aterrizado con `DB_UNIQUE_NAME=DBSDP_RAC`, `PDB_NAME=pdb01` y `RAC_INST1=srvsdp`. Aun debes completar servicio, SCAN, segunda instancia, hosts y homes antes de ejecutar los bloques operativos.

## 1. Online Redefinition

### 1.1 Crear tabla base

Objetivo: crear la tabla origen sobre la que luego validaras `DBMS_REDEFINITION`.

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

### 1.2 Verificar elegibilidad

Objetivo: confirmar que la tabla puede entrar al flujo de redefinicion online sin error.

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

### 1.3 Crear tabla intermedia

Objetivo: definir la estructura destino que recibira la copia online.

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

### 1.4 Iniciar, sincronizar y terminar

Objetivo: abrir la redefinicion, sincronizar cambios pendientes y cerrar el corte final.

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

## 2. Application Continuity

### 2.1 Crear servicio TAC en RAC

Objetivo: crear el servicio de Application Continuity sobre `DBSDP_RAC` y anclarlo inicialmente a `srvsdp`. Completa antes `<APP_SVC_PENDIENTE>` y `<RAC_INST2_PENDIENTE>`.

```bash
srvctl add service -db DBSDP_RAC   -service <APP_SVC_PENDIENTE>   -pdb pdb01   -preferred srvsdp   -available <RAC_INST2_PENDIENTE>   -failovertype AUTO   -failover_restore AUTO   -commit_outcome TRUE   -replay_init_time 600   -retention 86400   -notification TRUE   -drain_timeout 300   -stopoption IMMEDIATE   -role PRIMARY

srvctl start service -db DBSDP_RAC -service <APP_SVC_PENDIENTE>
srvctl config service -db DBSDP_RAC -service <APP_SVC_PENDIENTE>
```

### 2.2 Validar desde SQL Developer

Objetivo: capturar por que servicio e instancia entro la sesion del laboratorio.

```sql
select
    sys_context('USERENV','SERVICE_NAME')  as service_name,
    sys_context('USERENV','INSTANCE_NAME') as instance_name,
    sys_context('USERENV','SERVER_HOST')   as server_host,
    systimestamp                           as ts
from dual;
```

### 2.3 Relocate service

Objetivo: mover el servicio a la segunda instancia para observar el comportamiento del cliente.

```bash
srvctl relocate service -db DBSDP_RAC -service <APP_SVC_PENDIENTE> -oldinst srvsdp -newinst <RAC_INST2_PENDIENTE>
```

## 3. Edition-Based Redefinition

### 3.1 Habilitar editions y crear edition

Objetivo: preparar el esquema para una prueba simple de Edition-Based Redefinition.

```sql
alter user app_user enable editions;
create edition v2_ed as child of ora$base;
```

### 3.2 Package base y cambio en nueva edition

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

```sql
alter session set edition = v2_ed;

create or replace package body app_pkg as
  function get_version return varchar2 is
  begin
    return 'VERSION_V2';
  end;
end app_pkg;
/
```

## 4. Flashback

### 4.1 Flashback Query y Flashback Table

Objetivo: dejar lista una tabla que luego puedas consultar en el pasado o revertir.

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

```sql
alter table orders_fb enable row movement;
```

```sql
flashback table orders_fb
to timestamp to_timestamp_tz('2026-04-14 10:20:00.123456 -05:00',
                             'YYYY-MM-DD HH24:MI:SS.FF TZH:TZM');
```

### 4.2 Flashback Drop

```sql
create table orders_fb_drop as
select * from orders_fb;

drop table orders_fb_drop;
flashback table orders_fb_drop to before drop;
```

## 5. Resource Management

### 5.1 Crear plan y grupos

Objetivo: definir un plan minimo que permita observar cola y sesion activa maxima.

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

```sql
alter system set resource_manager_plan = 'LAB_RSRC_PLAN';
```

### 5.2 Cambiar sesiones al grupo batch

Objetivo: forzar el escenario de cola sobre el consumer group de menor prioridad.

```sql
begin
  dbms_resource_manager_privs.grant_switch_consumer_group(
    grantee_name   => 'APP_USER',
    consumer_group => 'LAB_BATCH_CG',
    grant_option   => false
  );
end;
/
```

```sql
declare
  l_old_group varchar2(128);
begin
  dbms_session.switch_current_consumer_group(
    'LAB_BATCH_CG',
    l_old_group,
    false
  );
end;
/
```

## 6. True Cache

### 6.1 Validaciones en primario y cache

Objetivo: comprobar que el primario y la capa True Cache ya estan disponibles antes de la lectura.

```sql
select * from v$true_cache;
select * from v$true_cache_stat;
select name, true_cache_service from v$active_services where name = 'SALES';
```

### 6.2 Datos de prueba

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

## 7. Real Application Testing

### 7.1 Tabla y workload

Objetivo: generar SQL suficiente para capturarlo en un SQL Tuning Set.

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

### 7.2 Crear STS y capturarlo

```sql
begin
  dbms_sqltune.create_sqlset(
    sqlset_name  => 'STS_RAT_LAB',
    description  => 'Workload para laboratorio RAT'
  );
end;
/
```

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

### 7.3 Ejecutar SPA

```sql
begin
  dbms_sqlpa.create_analysis_task(
    sqlset_name  => 'STS_RAT_LAB',
    task_name    => 'SPA_RAT_LAB',
    description  => 'Analisis SPA para laboratorio controlado'
  );
end;
/
```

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

```sql
create index rat_test_status_ix on rat_test(status);
```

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

## 8. JSON / Relational Duality

### 8.1 Tablas y duality view

Objetivo: construir el puente minimo entre tablas relacionales y JSON.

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

## 9. JSON Schema

### 9.1 Tabla JSON con validacion

Objetivo: tener una tabla JSON y validar un documento contra un schema.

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

```sql
select dbms_json_schema.validate_report(
         '{"orderId": 1002, "customer": "Laura", "amount": 99.90}',
         '{"type":"object","required":["orderId","customer","amount"],"properties":{"orderId":{"type":"integer"},"customer":{"type":"string"},"amount":{"type":"number"}}}'
       ) as validation_report
from dual;
```

## 10. Refreshable PDBs as replicas

### 10.1 Crear database link y refreshable clone

Objetivo: clonar `pdb01` hacia `pdb01_rep` para tener una replica refrescable de laboratorio.

```sql
create database link pdb01_link
connect to c##clone identified by "Password1#"
using 'pdb01_tns';
```

```sql
create pluggable database pdb01_rep
from pdb01@pdb01_link
refresh mode every 60 minutes;
```

```sql
alter pluggable database pdb01_rep open read only;
```

```sql
alter pluggable database pdb01_rep close immediate;
alter pluggable database pdb01_rep refresh;
alter pluggable database pdb01_rep open read only;
```

## 11. Multitenant general

### 11.1 Inventario

Objetivo: listar contenedores y servicios antes de cualquier cambio multitenant.

```sql
select con_id, name, open_mode, restricted
from v$pdbs
order by con_id;
```

### 11.2 Usuario comun y usuario local

```sql
create user c##lab_common identified by "Password1#" container=all;
grant create session to c##lab_common container=all;
```

```sql
alter session set container = pdb01;
create user app_local identified by "Password1#";
grant create session, create table to app_local;
```

### 11.3 Clonado local

```sql
alter session set container = cdb$root;
create pluggable database <PDB2_PENDIENTE> from pdb01;
alter pluggable database <PDB2_PENDIENTE> open read write;
```
