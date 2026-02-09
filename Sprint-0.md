# Definición del Producto
## Sección 1
### 1. Descripción del problema y solución de Software
Las organizaciones que dependen de activos físicos y maquinaria, presentan dificultades para gestionar de forma eficiente sus procesos de mantenimiento, debido a la dispersión de la información, la falta de estandarización de los datos y la ausencia de un control centralizado sobre las órdenes de mantenimiento. A raíz de esto, se generan retrasos, fallas no previstas y poca trazabilidad del historial de mantenimiento de equipos.
Como solución a esta problemática, se propone el desarrollo del módulo de mantenimiento del ERP SizeSoft; un software que permite gestionar de manera centralizada los datos, la programación de mantenimientos y las órdenes de servicio a través de una aplicación web.


## Sección 2

### Análisis de la competencia
Fracttal:
Company: Fractal
Cost:
- Basic Plan: From $35/user/month
- Professional Plan: From $50/user/month
- Enterprise Plan: Custom pricing
- Free plan available (limited to 3 users)

Description: Cloud-based CMMS platform with strong presence in Latin America. Offers work order management, preventive and predictive maintenance, asset management, inventory, and reporting. Known for its intuitive interface and robust mobile application. Includes IoT modules and predictive analysis with machine learning.
Differentiating factor for your solution: Your project could differentiate itself through vertical customization for specific uncovered sectors, native integration with local legacy systems, more accurate prediction algorithms based on data specific to your target industry, or enhanced collaborative functionalities for distributed maintenance teams.

 

## Sección 3

# Diseño de la arquitectura
### 1. Alcance
En estos 4 sprints, se diseñará y desarrollará el módulo de mantenimiento de SizeSoft, teniendo como resultado un MVP que incluye la gestión básica de los datos maestros fundamentales (como máquinas y equipos, tipos de mantenimiento, actividades, repuestos y operarios), junto con las transacciones esenciales del proceso de mantenimiento. El alcance se enfoca en permitir registrar, consultar y actualizar la información necesaria para ejecutar el flujo principal de mantenimiento. 

### 2. Dimensiones del sistema y Requisitos no funcionales
SizeSoft es utilizado por un estimado de 

### 3. Domain Modeling
- Machine: they are the ones who receive the maintenance in every plant.
- Plant: places where enterprises store the machines.
- MachineParts: they are the parts that, put together, ensamble the entire machine.
- Spares: they are the parts that the company has to replace other ones. 
- Maintenance: the specific maintenance that a machine requires (cleaning tubes, fixing needles, replacing battery, etc).

<img width="953" height="617" alt="image" src="https://github.com/user-attachments/assets/f883e763-4ca2-4474-85aa-c34e142d6eaf" />

### 4. Component Description
The maintenance module is divided in 3 main components: 
- Frontend -> for the user interface we are going to continue developing with Angular 21. Right now, SizeSoft has their frontend hosted on GoDaddy. This is going to be decided into 4 main modules or components: Masters, Transactions, Reports and Indicators.
- Backend -> the business logic is developed with ASP.NET and deployed in Azure. This layer is divided into 3 components: API Controllers (the one that is exposed to the frontend), business logic (the core application logic) and Data access (the one who fetches and uploads data from the data base).
- Data Base -> develop with SQL and also deployed in Azure.

### 5. Architecture Diagram
<img width="1705" height="1000" alt="image" src="https://github.com/user-attachments/assets/9b400031-c9fb-4642-aa4c-dd8947e839cd" />
