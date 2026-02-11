# Product Definition
## Section 1
### 1. Problem Description and Solution
Organizations that rely on physical assets and machinery often struggle to efficiently manage their maintenance processes due to scattered information, a lack of data standardization, and the absence of centralized control over maintenance orders. This results in delays, unforeseen failures, and poor traceability of equipment maintenance history.
To address this problem, we propose the development of a maintenance module for the SizeSoft ERP system; a software that allows centralized management of data, maintenance scheduling, and service orders through a web application.

### 2. Team & Roles 

## Team Members

| Role | Student | Email | Photo |
|------|---------|-------|-------|
| Project Manager | Manuel Arenas Lara | maarenasl@eafit.edu.co | <img src="https://raw.githubusercontent.com/josevegara04/SizeSoft/master/images/manuel.jpeg" width="200" height="200">|
| Lead Developer | Jose Benjamin Vega Ramirez | jbvegar@eafit.edu.co | <img src="https://github.com/user-attachments/assets/3df48fb7-2c24-4c1b-a584-914cf5feb66d" width="200" height="200"> |
| Frontend Dev | Miguel Angel Montoya Areiza | mamontoy11@eafit.edu.co | <img src="https://raw.githubusercontent.com/josevegara04/SizeSoft/master/images/miguel.jpeg" width="200" height="200">|
| Backend Dev | Samuel Santamaria | ssantamars@eafit.edu.co | <img src="https://raw.githubusercontent.com/josevegara04/SizeSoft/master/images/santa.jpeg" width="200" height="200">|
| QA Engineer | Erick Ochoa | esochoab@eafit.edu.co | <img src="https://raw.githubusercontent.com/josevegara04/SizeSoft/master/images/erick.jpeg" width="200" height="200">|


### 3. Target audience and Context
Context diagram


<img width="759" height="481" alt="Context diagram drawio" src="https://github.com/user-attachments/assets/11ab7cc3-feeb-4e17-a57e-4c7f390f8ba8" />



Target Audience

The SizeSoft – CMMS (Computerized Maintenance Management System) is designed for organizations that require a structured and efficient way to manage industrial equipment maintenance, regardless of their size or productive sector.

The main types of users who interact with the system are:

1. Operators (internal and external)

These users are responsible for executing maintenance activities on the machines.
They interact directly with the system to:

- Start maintenance activities.

- Finish maintenance activities.

- Record intervention times and technical observations.

Operators may be internal employees or external contractors, which allows the system to adapt to different organizational structures.

2. Administrative and management users

This group includes roles such as management, administration, maintenance managers, or plant supervisors.
They mainly use the system to:

- Consult operational information about machines.

- Access maintenance reports.

- Receive alerts related to maintenance, costs, and machine downtime.

- Analyze specific machine information to support decision-making.

Access to information is controlled through permission profiles, ensuring that each user can only view the data relevant to their role.


### 4. Interaction process description


https://drive.google.com/file/d/10h0URLGJ9KWW-FtRhR6x5GI0EaH6NqdS/view?usp=sharing


### 5. Glossary of terms

CMMS (Computerized Maintenance Management System): is a software system used to plan, track, execute, and analyze maintenance activities for equipment and assets, including work orders, schedules, resources, and maintenance history.


Preventive Maintenance: This is maintenance performed on a schedule. You act before a failure occurs, following a plan (e.g., every 3 months), to prevent future issues.


Predictive Maintenance: This is maintenance based on condition. You use sensors or data to know exactly when a part is about to fail and replace it just in time.


Reactive Maintenance: This is maintenance done by emergency. You act only when something has already broken or stopped working.


Masters: These are static and reference data. It is the base information that doesn't change frequently, such as the machine inventory, the spare parts list, and the operators' directory.


Transactions: These are dynamic and operational data. They represent the day-to-day actions, such as creating a service order, logging a completed maintenance task, or recording a plant incident.


## Section 2
### 1. Functional Requirements

FR01 – Spare Parts Catalog
The system must manage the spare parts inventory and its relationship to equipment/assets, allowing the registration of stock levels, storage locations, costs, and minimum stock thresholds to enable control and replenishment.

FR02 – Failure and Activity Classification
The system must allow parameterization of: (a) maintenance/failure causes, (b) maintenance types (preventive, corrective, predictive), and (c) standard service activities (including description and, where applicable, estimated duration/suggested resources).

FR03 – Operator and Profile Management
The system must allow the management of operators and profiles, including roles/permissions and knowledge/competency profiles, in accordance with the company’s requirements.

FR05 – Maintenance Scheduling
The system must allow the creation and management of a preventive maintenance schedule per equipment, based on time frequency (days/weeks/months) or usage (e.g., engine hours), ensuring the schedule is traceable and available for consultation.

FR06 – Work Order Management (WO)
The system must allow the creation, assignment, execution, and closure of work orders, linking at minimum: the equipment/asset, maintenance type, responsible technician, performed activities, used spare parts, and associated downtime.

FR07 – Plant Logbook (manual entry)
The system must allow the plant operator to manually enter and save events, incidents, and updates occurring during production shifts, storing them in a chronological logbook and associating at minimum: date/time, shift, operator, line/area or equipment, incident type, and description.

FR08 – Resource Consumption (spare parts, labor hours, and export)
Upon closing a work order, the system must record spare parts consumption and labor hours invested, update inventory according to the recorded consumption, and allow exporting the required report to Excel.

FR09 – Availability Report
The system must calculate uptime and downtime for each piece of equipment or production line.

FR10 – Management Indicators (Operational and Cost KPIs)
The system must generate automatic indicators and reports at minimum for:

Compliance with scheduled maintenance (on time).

Compliance with planned duration (planned vs. actual time).

Downtime (by equipment/line).

Maintenance cost vs. budget (if budget is managed).
Additionally, where applicable, MTBF and MTTR.

FR11 – Maintenance History
The system must allow querying the full intervention history for a specific asset, including work orders, dates, activities, spare parts, downtime, responsible parties, and costs, for auditing and recurring-failure analysis.

FR12 – Alerts (Email)
The system must generate and send email alerts for: upcoming maintenance, excessive downtime, and excessive costs.

FR13 – Reports
The system must allow generating reports for: equipment asset records (asset “life sheet”), maintenance history, inventories, scheduled vs. completed maintenance, spare parts consumption, and plant incidents.


### 2. Competitive analysis


### 1. **Fracttal:**


**Company: Fractal**

**Cost:**
- Basic Plan: From $35/user/month
- Professional Plan: From $50/user/month
- Enterprise Plan: Custom pricing
- Free plan available (limited to 3 users)

**Description:** Cloud-based CMMS platform with strong presence in Latin America. Offers work order management, preventive and predictive maintenance, asset management, inventory, and reporting. Known for its intuitive interface and robust mobile application. Includes IoT modules and predictive analysis with machine learning. 


**Differentiating factor for your solution:** Our project could differentiate itself through vertical customization for specific uncovered sectors, native integration with local legacy systems, more accurate prediction algorithms based on data specific to your target industry, or enhanced collaborative functionalities for distributed maintenance teams.

### 2. **Fiix (by Rockwell Automation)**

**Company:** Rockwell Automation

**Cost:**

- Starter Plan: Approximately $45/user/month
- Professional Plan: Approximately $89/user/month
- Enterprise Plan: Custom pricing

**Description:** Cloud-based CMMS with predictive maintenance capabilities, asset management, maintenance planning, and data analytics. Strong integration with industrial automation systems.

**Differentiating factor for your solution:** Could focus on a more intuitive and less complex interface, specific customization for local industries, more robust Spanish support, or an on-premise architecture for companies with cloud restrictions.

### 3. **Maintenance Connection (by Accruent)**

**Company: Accruent**

**Cost:**

- Approximately $70-90/user/month (varies by configuration)
- Annual licenses available
- Implementation and training with additional costs

**Description:** Complete CMMS system with work order management modules, preventive/predictive maintenance, inventory management, purchasing, and advanced reporting. Focused on medium and large enterprises.

**Differentiating factor for your solution:** Our project could stand out with a freemium model or lower initial cost, easier implementation and configuration (without external consultants), gamification to increase adoption by technicians, or specific modules for local industrial safety regulations.

 

## Section 3

### 1. Story Mapping

<img width="1630" height="948" alt="image" src="https://github.com/user-attachments/assets/6c5774ae-d8ce-4341-baa4-8f39f074660e" />



### 2. Backlog

https://github.com/users/josevegara04/projects/3

# Architectural Design
### 1. Scope
In these four sprints, the SizeSoft maintenance module will be designed and developed, resulting in an MVP that includes basic management of fundamental master data (such as machines and equipment, maintenance types, activities, spare parts, and operators), along with the essential transactions of the maintenance process. The scope focuses on enabling the recording, querying, and updating of the information necessary to execute the main maintenance workflow.

### 2. System dimensions and non functional requirements 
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


# Interface Desing
### 1. Prototype

<img width="1915" height="850" alt="image" src="https://github.com/user-attachments/assets/95e15d75-92b5-4847-87da-7f1e6c050088" />


<img width="1918" height="868" alt="image" src="https://github.com/user-attachments/assets/48d54f8e-71fe-417f-abe9-6a680a5659cf" />


<img width="1919" height="863" alt="image" src="https://github.com/user-attachments/assets/ada1c194-a032-4047-8848-660720d6b52c" />




### 2. Prototype test

Para probar el mockup entrar a este link: 

- https://www.figma.com/make/kln8hIodw4PkjZm4Gwowy4/Interfaz-de-Gesti%C3%B3n-de-Mantenimiento--Community-?p=f&fullscreen=1
