# PROYECTO 3 – BASES 2

**Institución:** Tecnológico de Costa Rica, Centro Académico de Limón  
**Curso:** Bases de Datos II  
**Grupo:** 60  
**Profesor:** Ing. Cristian Paz Campos Agüero  
**Semestre:** II Semestre 2026

## Estudiantes

| Nombre                   | Carnet     |
| ------------------------ | ---------- |
| Deislher Sanchez Funez   | 2023032794 |
| Natalia Granados Rosales | 2021144286 |

## Estado del proyecto 1,5

## Requisitos

- SQL Server (instancia local `localhost` con autenticación de Windows).
- SQL Server Management Studio (SSMS) o Azure Data Studio.
- Visual Studio con la extensión **SQL Server Integration Services Projects**.
- Power BI Desktop.

## Estructura del repositorio

| Ruta                                      | Contenido                                                                   |
| ----------------------------------------- | --------------------------------------------------------------------------- |
| `Scripts/`                                | Scripts SQL para crear las bases de datos, cargar datos y crear las vistas. |
| `proyectos/ETL BikeStores/`               | Solución SSIS con los paquetes de extracción, transformación y carga.       |
| `proyectos/Dashboard PBI/Dashboards.pbix` | Dashboards de Ventas e Inventario en Power BI.                              |

## Pasos para ejecutar el proyecto

### 1. Ejecutar los scripts SQL

Abrir cada script de la carpeta `Scripts/` en SSMS y ejecutarlos **en este orden**:

| #   | Script                 | Qué hace                                                                |
| --- | ---------------------- | ----------------------------------------------------------------------- |
| 1   | `CreateBSDatabase.sql` | Crea la base de datos fuente `BikeStores` con sus esquemas y tablas.    |
| 2   | `LoadBSData.sql`       | Inserta los datos de ejemplo en `BikeStores`.                           |
| 3   | `CreateStage.sql`      | Crea la base de datos de staging `BikeStoresStage` y sus tablas.        |
| 4   | `CreateDW.sql`         | Crea el data warehouse `BikeStoresDW` (dimensiones y tablas de hechos). |
| 5   | `DimdatePopulate.sql`  | Pobla la dimensión de fechas `DimDate`.                                 |
| 6   | `CreateViews.sql`      | Crea las vistas `vw_Sales` y `vw_Inventory` que usan los dashboards.    |

### 2. Ejecutar el ETL en SSIS

1. Abrir la solución `proyectos/ETL BikeStores/ETL BikeStores.slnx` en Visual Studio.
2. Verificar que los administradores de conexión (`localhost.BikeStores`, `localhost.BikeStoresStage` y `localhost.BikeStoresDW`) apunten a la instancia correcta. Por defecto usan `localhost` con autenticación de Windows.
3. Ejecutar el paquete **`Orquestador.dtsx`** (clic derecho → _Ejecutar paquete_). Este paquete corre todo el proceso en orden:
   - **Extract:** copia las tablas de `BikeStores` a `BikeStoresStage`.
   - **Transform:** carga las dimensiones (`Customers`, `Orders`, `Products`, `Staffs`, `Stores`) en `BikeStoresDW`.
   - **Load:** carga las tablas de hechos `FactOrders` y `FactInventory`.
4. Confirmar que todas las tareas terminen en verde.

### 3. Ver el dashboard en Power BI

1. Abrir `proyectos/Dashboard PBI/Dashboards.pbix` con Power BI Desktop.
2. Si se solicita, configurar la conexión al servidor `localhost` y la base de datos `BikeStoresDW` (autenticación de Windows).
3. Presionar **Actualizar** para cargar los datos más recientes del data warehouse.
4. Revisar las páginas de **Ventas** e **Inventario**.
