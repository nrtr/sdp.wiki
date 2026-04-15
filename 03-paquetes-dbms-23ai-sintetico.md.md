# Paquetes DBMS destacados de la imagen - resumen sintetico con microtalleres

![Mapa de paquetes DBMS](./assets/dbms-packages-23ai.png)

## 0. Como usar este archivo

Este documento mantiene el estilo **sintetico**, pero ya no se queda solo en la descripcion del paquete: agrega **microtalleres rapidos** para que puedas demostrar como funciona cada paquete desde SQL Developer.

### Enfoque de entorno

- Perspectiva operativa: **Oracle RAC en OCI**.
- Para la mayoria de paquetes, RAC/OCI no cambia la sintaxis; cambia el contexto de conexion: entra por servicio, documenta PDB/instancia y ejecuta el ejercicio en la PDB correcta.
- Valores ya aterrizados del entorno: `DBSDP_RAC`, `pdb01`, `srvsdp`.
- Valores aun pendientes: `<APP_SVC_PENDIENTE>`, `<SCAN_HOST_PENDIENTE>`, `<RAC_INST2_PENDIENTE>`.

## 1. Referencia base

- Indice oficial de paquetes PL/SQL de Oracle:  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/arpls/>
- Introduccion a paquetes PL/SQL suministrados por Oracle:  
  <https://docs.oracle.com/en/database/oracle/oracle-database/23/arpls/introduction-to-oracle-supplied-plsql-packages-and-types.html>
- Patron util para navegar por paquete:  
  `https://docs.oracle.com/en/database/oracle/oracle-database/23/arpls/DBMS_<PAQUETE>.html`

## 2. Mapa rapido de paquetes

| Paquete | Para que sirve | Tipo de demo recomendada |
|---|---|---|
| `DBMS_RANDOM` | generar datos sinteticos | POBlar tablas de prueba |
| `DBMS_STATS` | recopilar estadisticas del optimizador | comparar antes/despues |
| `DBMS_LOCK` | locks definidos por usuario | coordinar dos sesiones |
| `DBMS_SCHEDULER` | jobs y calendarios | lanzar una tarea corta |
| `DBMS_JSON` | data guide y operaciones JSON | inspeccionar estructura |
| `DBMS_JSON_SCHEMA` | validar JSON schema | aceptar/rechazar documentos |
| `DBMS_LOB` | trabajar con CLOB/BLOB | leer, recortar, concatenar |
| `DBMS_CRYPTO` | hash y cifrado | generar hash SHA |
| `DBMS_REDEFINITION` | online redefinition | mini redefinition guiada |
| `DBMS_RLS` | seguridad por filas | filtrar filas por contexto |
| `DBMS_REDACT` | enmascaramiento dinamico | ocultar columnas sensibles |
| `DBMS_AQ` | colas transaccionales | enviar y consumir mensaje |
| `DBMS_CLOUD` | integracion cloud | importar/exportar si ya hay credenciales |
| `DBMS_CONNECTION_POOL` | DRCP | ajustar pool residente |
| `DBMS_COMPRESSION` | estimar compresion | comparar opciones |
| `DBMS_DATA_MINING` | ML en base | demo aparte, mas larga |
| `DBMS_BLOCKCHAIN_TABLE` | blockchain tables | demo aparte, requiere mas preparacion |

## 3. Talleres rapidos

> Regla practica: en cada taller captura al inicio `SERVICE_NAME`, `CON_NAME` e `INSTANCE_NAME` para dejar evidencia de por donde entraste al RAC.

### 3.1 Taller rapido - `DBMS_RANDOM`

**Que demuestra:** como generar datos sinteticos para poblar tablas sin depender de archivos externos.

**Preparacion**

```sql
create table rnd_orders (
  id         number primary key,
  customer   varchar2(30),
  amount     number(10,2),
  status     varchar2(20),
  created_at timestamp default systimestamp
);
```

**Ejercicio completo**

```sql
begin
  for i in 1..20 loop
    insert into rnd_orders(id, customer, amount, status)
    values (
      i,
      dbms_random.string('U', 8),
      round(dbms_random.value(10, 5000), 2),
      case when mod(i,2)=0 then 'OPEN' else 'CLOSED' end
    );
  end loop;
  commit;
end;
/
```

```sql
select *
from rnd_orders
order by id;
```

**Que mirar:** datos distintos por fila y volumen de prueba listo para otros talleres.

---

### 3.2 Taller rapido - `DBMS_STATS`

**Que demuestra:** como recopilar estadisticas para que el optimizador tenga una foto actual de la tabla.

**Ejercicio completo**

```sql
exec dbms_stats.gather_table_stats(user, 'RND_ORDERS');
```

```sql
select table_name, num_rows, last_analyzed
from user_tab_statistics
where table_name = 'RND_ORDERS';
```

**Que mirar:** `LAST_ANALYZED` poblado y `NUM_ROWS` coherente con la carga anterior.

---

### 3.3 Taller rapido - `DBMS_LOCK`

**Que demuestra:** como coordinar dos sesiones con un lock definido por usuario.

**Sesion A**

```sql
set serveroutput on

declare
  l_handle varchar2(128);
  l_result number;
begin
  dbms_lock.allocate_unique('LAB_LOCK_01', l_handle);
  l_result := dbms_lock.request(
                lockhandle        => l_handle,
                lockmode          => dbms_lock.x_mode,
                timeout           => 0,
                release_on_commit => false);
  dbms_output.put_line('Sesion A result=' || l_result);
  dbms_lock.sleep(20);
  l_result := dbms_lock.release(l_handle);
  dbms_output.put_line('Sesion A release=' || l_result);
end;
/
```

**Sesion B**

```sql
set serveroutput on

declare
  l_handle varchar2(128);
  l_result number;
begin
  dbms_lock.allocate_unique('LAB_LOCK_01', l_handle);
  l_result := dbms_lock.request(
                lockhandle        => l_handle,
                lockmode          => dbms_lock.x_mode,
                timeout           => 3,
                release_on_commit => false);
  dbms_output.put_line('Sesion B result=' || l_result);
end;
/
```

**Que mirar:** la sesion B debe esperar o devolver timeout mientras A mantiene el lock.

---

### 3.4 Taller rapido - `DBMS_SCHEDULER`

**Que demuestra:** como crear un job muy simple que corre dentro de la base y deja traza.

**Preparacion**

```sql
create table job_log (
  id number generated always as identity,
  msg varchar2(200),
  created_at timestamp default systimestamp
);
```

**Ejercicio completo**

```sql
begin
  dbms_scheduler.create_job(
    job_name        => 'JOB_LOG_DEMO',
    job_type        => 'PLSQL_BLOCK',
    job_action      => q'[begin insert into job_log(msg) values ('job ejecutado'); commit; end;]',
    start_date      => systimestamp + interval '10' second,
    enabled         => true,
    auto_drop       => true,
    comments        => 'Demo corta de DBMS_SCHEDULER'
  );
end;
/
```

```sql
select msg, created_at
from job_log
order by id;
```

**Que mirar:** una fila nueva despues de la hora programada.

---

### 3.5 Taller rapido - `DBMS_JSON` y `DBMS_JSON_SCHEMA`

**Que demuestra:** validacion sencilla de documentos JSON y lectura de estructura.

**Preparacion**

```sql
create table orders_json (
  id       number primary key,
  payload  json
);
```

**Insert valido**

```sql
insert into orders_json values (
  1,
  json('{"orderId":1001,"customer":"Nestor","amount":150.75}')
);
commit;
```

**Validacion de schema**

```sql
select dbms_json_schema.validate_report(
         '{"orderId":1002,"customer":"Laura","amount":99.90}',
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

**Crear indice JSON de apoyo**

```sql
create search index orders_json_si on orders_json (payload) for json;
```

**Data guide rapido**

```sql
select json_serialize(
         dbms_json.get_index_dataguide(
           schema_name => user,
           table_name  => 'ORDERS_JSON',
           column_name => 'PAYLOAD'
         ) pretty
       ) as data_guide
from dual;
```

**Que mirar:** el reporte de validacion y la estructura JSON descubierta por el data guide.

---

### 3.6 Taller rapido - `DBMS_LOB`

**Que demuestra:** operaciones basicas sobre CLOB.

**Preparacion**

```sql
create table doc_lob_demo (
  id number primary key,
  doc clob
);

insert into doc_lob_demo values (
  1,
  'Oracle RAC en OCI permite desacoplar el cliente del nodo gracias al servicio y al SCAN.'
);
commit;
```

**Ejercicio completo**

```sql
select dbms_lob.getlength(doc) as lob_len,
       dbms_lob.substr(doc, 25, 1) as primer_fragmento
from doc_lob_demo
where id = 1;
```

```sql
update doc_lob_demo
set doc = doc || ' Esta linea fue anexada en el taller DBMS_LOB.'
where id = 1;
commit;
```

```sql
select dbms_lob.substr(doc, 200, 1) as doc_actualizado
from doc_lob_demo
where id = 1;
```

**Que mirar:** longitud del LOB, substring inicial y concatenacion final.

---

### 3.7 Taller rapido - `DBMS_CRYPTO`

**Que demuestra:** generacion de hash para integridad basica.

```sql
select rawtohex(
         dbms_crypto.hash(
           utl_i18n.string_to_raw('DBSDP_RAC:pdb01:srvsdp', 'AL32UTF8'),
           dbms_crypto.hash_sh256
         )
       ) as sha256_hash
from dual;
```

**Que mirar:** una huella SHA-256 reproducible sobre una cadena controlada.

---

### 3.8 Taller rapido - `DBMS_REDEFINITION`

**Que demuestra:** el paso minimo para validar que una tabla es candidata a Online Redefinition.

**Preparacion**

```sql
create table redef_demo (
  id number primary key,
  note varchar2(100)
);

insert into redef_demo values (1, 'fila base');
commit;
```

**Validacion minima**

```sql
begin
  dbms_redefinition.can_redef_table(
    uname        => user,
    tname        => 'REDEF_DEMO',
    options_flag => dbms_redefinition.cons_use_pk
  );
end;
/
```

**Extension opcional**

```sql
create table redef_demo_int (
  id number primary key,
  note varchar2(100),
  source_system varchar2(20)
);
```

**Que mirar:** si `CAN_REDEF_TABLE` no falla, ya tienes la evidencia minima para pasar al taller completo del archivo `01`.

---

### 3.9 Taller rapido - `DBMS_RLS`

**Que demuestra:** como filtrar filas por contexto de aplicacion.

> Requiere privilegios DBA o un usuario con permisos para crear el contexto y la politica.

**Preparacion**

```sql
create table rls_demo (
  id number primary key,
  owner_code varchar2(20),
  note varchar2(100)
);

insert into rls_demo values (1, 'TEAM_A', 'dato A1');
insert into rls_demo values (2, 'TEAM_B', 'dato B1');
commit;
```

```sql
create or replace package lab_ctx_pkg as
  procedure set_owner(p_owner varchar2);
end;
/

create or replace package body lab_ctx_pkg as
  procedure set_owner(p_owner varchar2) is
  begin
    dbms_session.set_context('LAB_CTX', 'OWNER_CODE', p_owner);
  end;
end;
/

create or replace context lab_ctx using lab_ctx_pkg;
/
```

```sql
create or replace function rls_demo_policy(
  p_schema varchar2,
  p_object varchar2
) return varchar2 is
begin
  return 'owner_code = sys_context(''LAB_CTX'',''OWNER_CODE'')';
end;
/
```

```sql
begin
  dbms_rls.add_policy(
    object_schema   => user,
    object_name     => 'RLS_DEMO',
    policy_name     => 'RLS_DEMO_POL',
    function_schema => user,
    policy_function => 'RLS_DEMO_POLICY'
  );
end;
/
```

```sql
begin
  lab_ctx_pkg.set_owner('TEAM_A');
end;
/

select * from rls_demo order by id;
```

**Que mirar:** solo deben verse las filas del `OWNER_CODE` seteado en el contexto.

---

### 3.10 Taller rapido - `DBMS_REDACT`

**Que demuestra:** enmascaramiento dinamico sobre una columna sensible.

> Requiere privilegios para administrar redaction policies.

**Preparacion**

```sql
create table redact_demo (
  id number primary key,
  customer varchar2(50),
  card_number varchar2(30)
);

insert into redact_demo values (1, 'Nestor', '4111111111111111');
commit;
```

**Ejercicio completo**

```sql
begin
  dbms_redact.add_policy(
    object_schema => user,
    object_name   => 'REDACT_DEMO',
    column_name   => 'CARD_NUMBER',
    policy_name   => 'REDACT_CARD_POL',
    function_type => dbms_redact.full,
    expression    => '1=1'
  );
end;
/
```

```sql
select * from redact_demo;
```

**Que mirar:** la tarjeta debe salir redactada segun la politica aplicada.

## 4. Talleres que puedes agregar despues

Si luego quieres ampliar el anexo de paquetes, los siguientes merecen un archivo aparte o un demo mas preparado:

- `DBMS_AQ`: cola transaccional con `enqueue` y `dequeue`
- `DBMS_CLOUD`: requiere credenciales y bucket / Object Storage
- `DBMS_CONNECTION_POOL`: mejor demostrarlo desde el lado operativo de DRCP
- `DBMS_COMPRESSION`: ideal con tablas mas grandes para comparar beneficios
- `DBMS_DATA_MINING`: requiere un flujo de modelado mas extenso
- `DBMS_BLOCKCHAIN_TABLE`: conviene montarlo como demo especifica de integridad

## 5. Recomendacion practica para GitHub

Para que este archivo quede comodo en el repositorio:

1. deja cada taller como bloque independiente,
2. marca si corre en SQL Developer o si necesita DBA,
3. conserva una consulta inicial de `sys_context` para documentar instancia/PDB/servicio,
4. agrega una seccion de limpieza al final si decides productivizarlo.
