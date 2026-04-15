# Oracle Database Labs en Markdown

Coleccion de archivos Markdown listos para GitHub, con laboratorios guiados y un anexo de comandos, **ajustados a tu contexto de Oracle RAC en OCI**.

## Estructura

- [`00-parametros-y-personalizacion-rac-oci.md`](./00-parametros-y-personalizacion-rac-oci.md)  
  Parametrizacion del entorno, placeholders pendientes y mapa rapido de reemplazo.

- [`01-laboratorio-controlado-rac-oci.md`](./01-laboratorio-controlado-rac-oci.md)  
  Laboratorio controlado con SQL Developer para:
  - Online Redefinition
  - Application Continuity
  - Edition-Based Redefinition
  - Flashback
  - Resource Management
  - True Cache
  - Real Application Testing

- [`02-laboratorio-json-duality-multitenant.md`](./02-laboratorio-json-duality-multitenant.md)  
  Laboratorio controlado con SQL Developer para:
  - JSON / Relational Duality
  - JSON Schema
  - Refreshable PDBs as replicas
  - Ejercicios generales de multitenant

- [`03-paquetes-dbms-23ai-sintetico.md`](./03-paquetes-dbms-23ai-sintetico.md)  
  Resumen sintetico y **microtalleres rapidos** de paquetes DBMS destacados de la imagen proporcionada.

- [`99-anexo-comandos-numerado.md`](./99-anexo-comandos-numerado.md)  
  Anexo con comandos numerados, explicados y listos para copiar/adaptar.

## Valores ya aterrizados

- DB Unique Name: `DBSDP_RAC`
- PDB principal: `pdb01`
- Instancia RAC 1: `srvsdp`

## Valores aun pendientes

- Servicio principal de aplicacion: `<APP_SVC_PENDIENTE>`
- SCAN host: `<SCAN_HOST_PENDIENTE>`
- Instancia RAC 2: `<RAC_INST2_PENDIENTE>`
- DB host 1 / 2: `<DB_HOST1_PENDIENTE>` / `<DB_HOST2_PENDIENTE>`
- ORACLE_HOME: `<ORACLE_HOME_PENDIENTE>`
- GRID_HOME: `<GRID_HOME_PENDIENTE>`

## Nota de version

- El archivo `01` esta orientado principalmente a **Oracle Database 19c RAC en OCI**.  
- La seccion de **True Cache** requiere **Oracle Database 23ai / Oracle AI Database**.  
- El archivo `02` mezcla ejercicios de **Oracle AI Database 23ai** (JSON Duality y JSON Schema) con ejercicios de **Multitenant / Refreshable PDBs** que puedes correr en 19c/23 segun tu entorno.

## Activos

- Imagen de paquetes DBMS: [`assets/dbms-packages-23ai.png`](./assets/dbms-packages-23ai.png)
