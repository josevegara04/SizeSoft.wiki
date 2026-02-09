# Definición del Producto
## Sección 1
### 1. Descripción del problema y solución de Software
Las organizaciones que dependen de activos físicos y maquinaria, presentan dificultades para gestionar de forma eficiente sus procesos de mantenimiento, debido a la dispersión de la información, la falta de estandarización de los datos y la ausencia de un control centralizado sobre las órdenes de mantenimiento. A raíz de esto, se generan retrasos, fallas no previstas y poca trazabilidad del historial de mantenimiento de equipos.
Como solución a esta problemática, se propone el desarrollo del módulo de mantenimiento del ERP SizeSoft; un software que permite gestionar de manera centralizada los datos, la programación de mantenimientos y las órdenes de servicio a través de una aplicación web.

### 2 Team & Roles 

## Team Members

| Role | Student | Email | Photo |
|------|---------|-------|-------|
| Project Manager | Manuel Arenas Lara | maarenasl@eafit.edu.co | <img src="https://raw.githubusercontent.com/josevegara04/SizeSoft/master/images/manuel.jpeg" width="200" height="200">|
| Lead Developer | Jose Benjamin Vega Ramirez | jbvegar@eafit.edu.co  |
| Frontend Dev | Miguel Angel Montoya Areiza | mamontoy11@eafit.edu.co | <img src="https://raw.githubusercontent.com/josevegara04/SizeSoft/master/images/miguel.jpeg" width="200" height="200">|
| Backend Dev | Samuel Santamaria | ssantamars@eafit.edu.co |
| QA Engineer | Erick Ochoa | esochoab@eafit.edu.co |


## Sección 2
### Requisitos Funcionales

### Análisis de la competencia
<img src="https://www.google.com/imgres?q=fracttal&imgurl=https%3A%2F%2Fwww.fracttal.com%2Fhubfs%2FFracttal%2520Website%25202021%2Fsistema%2Ffeatured%2Ffeatured.webp&imgrefurl=https%3A%2F%2Fwww.fracttal.com%2Fes%2Fcontacto&docid=18L1TvNBmRRJ2M&tbnid=jshbRmKC5SVTKM&vet=12ahUKEwjq0aiqp82SAxXNRzABHVz7CF8QnPAOegQIGRAB..i&w=1916&h=958&hcb=2&ved=2ahUKEwjq0aiqp82SAxXNRzABHVz7CF8QnPAOegQIGRAB" width="80">

1. **Fracttal:**


**Company: Fractal**

**Cost:**
- Basic Plan: From $35/user/month
- Professional Plan: From $50/user/month
- Enterprise Plan: Custom pricing
- Free plan available (limited to 3 users)

**Description:** Cloud-based CMMS platform with strong presence in Latin America. Offers work order management, preventive and predictive maintenance, asset management, inventory, and reporting. Known for its intuitive interface and robust mobile application. Includes IoT modules and predictive analysis with machine learning. 


**Differentiating factor for your solution:** Your project could differentiate itself through vertical customization for specific uncovered sectors, native integration with local legacy systems, more accurate prediction algorithms based on data specific to your target industry, or enhanced collaborative functionalities for distributed maintenance teams.

2. **Fiix (by Rockwell Automation)**

**Company:** Rockwell Automation

**Cost:**

- Starter Plan: Approximately $45/user/month
- Professional Plan: Approximately $89/user/month
- Enterprise Plan: Custom pricing

**Description:** Cloud-based CMMS with predictive maintenance capabilities, asset management, maintenance planning, and data analytics. Strong integration with industrial automation systems.

**Differentiating factor for your solution:** Could focus on a more intuitive and less complex interface, specific customization for local industries, more robust Spanish support, or an on-premise architecture for companies with cloud restrictions.

3. **Maintenance Connection (by Accruent)**

**Company: Accruent**

**Cost:**

- Approximately $70-90/user/month (varies by configuration)
- Annual licenses available
- Implementation and training with additional costs

**Description:** Complete CMMS system with work order management modules, preventive/predictive maintenance, inventory management, purchasing, and advanced reporting. Focused on medium and large enterprises.

**Differentiating factor for your solution:** Your project could stand out with a freemium model or lower initial cost, easier implementation and configuration (without external consultants), gamification to increase adoption by technicians, or specific modules for local industrial safety regulations.

 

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
