# Bussines Case
---
## Operatión Budget
| ITEM | UNIT | UNIT COST (COP) | QUANTITY | SUBTOTAL (COP) |
|------|------|------------------:|---------:|----------------:|
| Personnel (developers / analysts / QA) | Person / Month | 2,000,000 | 5 | 10,000,000 |
| Equipment (laptops, peripherals, internet) | Unit | 2,000,000 | 5 | 10,000,000 |
| Software Licenses / Digital Assets | License / Month | 300,000 | 5 | 1,500,000 |
| Transportation / Meetings / Client Visits | Trip / Month | 200,000 | 5 | 1,000,000 |
| Intellectual Property Registration | Service | 1,500,000 | 1 | 1,500,000 |
| Advertising / Promotion / Demo Materials | Campaign | 1,000,000 | 1 | 1,000,000 |
| Deployment / Ops | Service / Month |
| **TOTAL** |  |  |  | **25,000,000 COP** |

## Fixed Cost

Fixed costs remain constant regardless of the number of customers or subscriptions.

| Item | Monthly Value (COP) |
|------|---------------------:|
| Cloud Hosting / Servers | 200,000 |
| Technical Support / Customer Service | 1,500,000 |
| Maintenance & Updates Developer | 3,000,000 |
| Administrative / Accounting Costs | 800,000 |
| Marketing / Digital Advertising | 700,000 |
| Office / Internet / Utilities | 500,000 |
| Software Tools & Licenses | 350,000 |
| **TOTAL FIXED COSTS** | **7,050,000 COP** |

- **Cloud Hosting / Servers:** infrastructure for hosting the ERP module.  
- **Technical Support:** personnel handling incidents and customer requests.  
- **Maintenance Team:** developers responsible for bug fixes and improvements.  
- **Administrative Costs:** billing, accounting, and management.  
- **Marketing:** campaigns to acquire and retain customers.  

## Variable Costs

Variable costs increase depending on the number of clients or the level of service usage.

| Item | Value per Unit / Client (COP) |
|------|------------------------------:|
| Cloud Storage / Database Usage per Client | 50,000 |
| Implementation / Onboarding per Client | 500,000 |
| Training / User Support per Client | 300,000 |
| Customization / Additional Integrations | 1,000,000 |
| Transactional Infrastructure Usage | 50,000 |

- **Implementation / Onboarding:** initial setup and migration process.  
- **Training:** sessions for client teams.  
- **Customization:** adapting the module to specific operational needs.

### Notes

### Cloud Hosting / Servers
This estimate is based on real cloud services suitable for an MVP or early-stage ERP module:

Example infrastructure:

- **Amazon Lightsail** instance (2GB RAM): approximately **$12 USD/month**
- Small **Managed Database** service: approximately **$15 USD/month**
- Backups / Storage: approximately **$5 USD/month**

Estimated total:

- Around **$32 USD/month ≈ 130,000 COP/month**

A budget of **200,000 COP/month** was allocated to include growth margin or additional infrastructure usage.

Alternative providers:

- DigitalOcean Droplet + Managed DB  
- AWS EC2 + RDS  
- Azure App Services / SQL Database  

---

### Software Tools & Licenses
This estimate is based on common tools used by a 5-member software development team:

Examples:

- **GitHub Team** → $4 USD/user/month × 5 users = **$20 USD/month**
- **Figma Professional** → $15 USD/editor/month × 2 editors = **$30 USD/month**
- **Postman Basic** or similar API tools → **$14 USD/month**
- Domain, email, and miscellaneous tools → **$10 USD/month**

Estimated total:

- Around **$74 USD/month ≈ 300,000 COP/month**

The budget of **350,000 COP/month** includes contingency for additional subscriptions.

---

### Technical Support / Customer Service
At the MVP stage, a full-time support employee may not be required.

This estimate considers:

- Freelance or part-time support staff
- Handling incidents, customer requests, and onboarding questions

Estimated monthly cost:

- **1,500,000 COP/month**

---

### Maintenance & Updates Developer
This includes one part-time or freelance developer responsible for:

- Bug fixes
- Small feature updates
- Performance improvements
- Database maintenance

Estimated monthly cost:

- **3,000,000 COP/month**

This is more realistic than maintaining a full development team after launch.

---

### Administrative / Accounting Costs
Includes operational administrative expenses such as:

- Billing and invoicing
- Accounting services
- Legal or contractual paperwork
- Business management tasks

Estimated monthly cost:

- **800,000 COP/month**

---

### Marketing / Digital Advertising
For an early-stage B2B ERP product, marketing can include:

- Meta Ads / LinkedIn Ads
- Demo materials
- Sales presentations
- Prospecting campaigns

Estimated monthly cost:

- **700,000 COP/month**

This is more realistic than large-scale campaigns in the MVP stage.

---

### Office / Internet / Utilities
Includes:

- Internet service contribution
- Electricity / utilities
- Workspace or coworking support

Estimated monthly cost:

- **500,000 COP/month**

---

### Variable Costs
These costs scale according to the number of active customers or service usage.

#### Cloud Storage / Database Usage per Client
Additional storage, backups, and database consumption per client.

Estimated:

- **50,000 COP/client**

#### Implementation / Onboarding per Client
Initial configuration and deployment process.

Estimated:

- **500,000 COP/client**

#### Training / User Support per Client
Training sessions and initial support for client personnel.

Estimated:

- **300,000 COP/client**

#### Customization / Additional Integrations
Adapting the module to specific client requirements.

Estimated:

- **1,000,000 COP/client**

#### Transactional Infrastructure Usage
Additional server/API/database usage due to active client operations.

Estimated:

- **50,000 COP/client**

# Risks

This section identifies the main risks associated with the **development, deployment, and operation** of the **SizeSoft Maintenance Module**, evaluates their probability and impact, and defines responsibilities for risk management.

---

## Risk Inventory

| Code | Risk | Description |
|------|------|-------------|
| R1 | Server Failure | Unexpected downtime of the cloud server or database service affecting system availability. |
| R2 | Integration Failure | Problems integrating the Maintenance Module with existing ERP modules such as Inventory or Production. |
| R3 | Delays in Development | Project delays caused by underestimated tasks, technical issues, or lack of coordination. |
| R4 | Loss of Data | Loss or corruption of maintenance records due to software bugs or infrastructure failure. |
| R5 | Security Breach | Unauthorized access, data leaks, or cyberattacks affecting sensitive company information. |
| R6 | Low User Adoption | Clients or internal users resist adopting the module due to complexity or lack of training. |
| R7 | Budget Overrun | Development or operational costs exceed initial estimations. |
| R8 | Cloud Service Cost Increase | Unexpected increases in AWS, Azure, or other cloud provider pricing. |
| R9 | Key Team Member Unavailability | Loss or absence of an important developer, analyst, or stakeholder. |
| R10 | Legal / Compliance Issues | Failure to comply with data protection laws or software licensing regulations. |

---

## Probability and Impact Matrix

The following matrix places each risk according to its probability and impact level.

| Code | Probability | Impact | Risk Level |
|------|-------------|--------|------------|
| R1 | Possible | Critical | Moderate |
| R2 | Possible | Moderate | Moderate |
| R3 | Very Probable | Moderate | Moderate |
| R4 | Possible | Critical | Moderate |
| R5 | Possible | Catastrophic | High |
| R6 | Very Probable | Marginal | Low |
| R7 | Possible | Moderate | Moderate |
| R8 | Rare | Moderate | Low |
| R9 | Possible | Moderate | Moderate |
| R10 | Rare | Critical | Moderate |

### Risk Level Legend

- **Minimal Risk** → Monitor only  
- **Low Risk** → Preventive actions recommended  
- **Moderate Risk** → Mitigation plan required  
- **High Risk** → Immediate mitigation required  
- **Extreme Risk** → Escalation and contingency plan required  

---

## Risk Mitigation Actions

| Code | Mitigation Strategy |
|------|---------------------|
| R1 | Use reliable cloud providers, backups, and monitoring tools. |
| R2 | Define API contracts and perform integration testing early. |
| R3 | Use Agile/Scrum planning with sprint monitoring. |
| R4 | Implement automatic backups and recovery procedures. |
| R5 | Use authentication, encryption, and security best practices. |
| R6 | Provide onboarding, documentation, and training. |
| R7 | Monitor expenses and maintain contingency budget. |
| R8 | Optimize infrastructure usage and compare providers. |
| R9 | Cross-train team members and document processes. |
| R10 | Review compliance requirements and licensing terms. |

---

## RACI Matrix – Risk Management

This RACI matrix defines the level of involvement of project members in risk management activities.

| Risk Management Activity | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder | Development Team |
|--------------------------|--------------------|-------------------|----------------|-------------|------------------|
| 1. Identify Risks | A | R | C | I | C |
| 2. Analyze Probability and Impact | C | R | A | I | C |
| 3. Define Mitigation Plans | C | R | A | I | C |
| 4. Monitor Risks During Sprints | I | A | R | I | C |
| 5. Escalate Critical Risks | A | R | C | I | I |
| 6. Implement Technical Mitigation | I | C | A | I | R |
| 7. Review and Update Risk Register | C | A | R | I | C |

---

## RACI Legend

- **R (Responsible):** Performs the task  
- **A (Accountable):** Ultimately accountable for completion  
- **C (Consulted):** Provides input and expertise  
- **I (Informed):** Kept updated on progress  

---

# Testing Strategy

Defines the **Usability Testing Protocol (planning only)** and the **Automated Testing Strategy** for the Maintenance Module within the SizeSoft ERP ecosystem.

---

## Usability Testing Protocol (Sprint 3 Planning)

##  Objective
Evaluate the usability of the ERP SizeSoft maintenance module in order to guarantee an effective, efficient, and satisfactory experience for the end users of the client company, identifying navigation, comprehension, and workflow issues before the production launch.

---

## Methodology
Moderated tests will be carried out with five users at the client company's facilities. Each participant will be assigned specific tasks within the ERP SizeSoft maintenance module, and effectiveness, efficiency, and satisfaction metrics will be recorded through direct observation, note-taking, and screen recording.

### Equipment and tools
- 2 computadores con acceso al entorno de pruebas del ERP SizeSoft
- Cronómetro para medición de tiempos por tarea
- Software de grabación de pantalla (OBS o similar)
- Formulario de registro de observaciones (digital o en papel)
- Cuestionario SUS impreso o en formulario digital

---

## Test logistics
- Place: Client company facilities / To be confirmed with SizeSoft client.
- Date: To be confirm-Sprint 3
- Preparation time: Preparation time: 30 minutes before the start of the tests.
- Start time: To be confirmed with the client.
- Session duration: Approximately 45–60 minutes per participant.

---

## Role and responsability

| Role | Responsibility |
|------|---------------|
| Moderator (1 student) | Guide the test, read the scenarios and instructions, record observations. |
| Observers/Timekeepers (2 students) | Take note of errors, times, moments of confusion, and relevant behaviors. |
| Technical support (1 student) | Ensure the correct functioning of the testing environment and recording. |
| Coordinator (1 student) | Manage the flow of participants, timing, and session materials. |
| 5 end users | Participate in the evaluation by executing the assigned tasks. |

---

## Sample

The participants will be real users from the maintenance and production area of the SizeSoft client company. 5 users will be selected with the following profiles:
| # | Profile | Justification |
|---|---------|---------------|
| 1–2 | Maintenance technicians | Primary users of the module; they execute records, service orders, and consult history logs. |
| 3 | Maintenance manager / Supervisor | Makes decisions based on reports, alerts, and operational indicators of the module. |
| 4 | Production operator | Interacts with the plant log and maintenance scheduling from their area. |
| 5 | System administrator / IT | Configures alerts, manages the catalog, and administers the AI assistant. |

---

## Session Activity Flow
- Equipment preparation: verify access to the testing environment, start recording, and set up materials.
- User contextualization: explain the purpose of the study and clarify that the system is being evaluated, not the user.
- Signing of the informed consent form.
- Session execution: the moderator reads each scenario and instruction; the user performs the tasks while the team observes without interfering. Pre and post-task questions are applied.
- SUS questionnaire completion after all tasks are finished.

---

## Hypotheses, Tasks and Questions
The following are the six usability hypotheses corresponding to the epics of the maintenance module, each one with its associated task and research questions.

### Hypothesis #1: Machine and Parts Catalog Management
If the registration and consultation of a machine's parts and spare parts is organized in a clear technical sheet with visible validations, users will be able to complete the registration without errors and in less than 3 minutes, reducing dependency on external documents.

**Previous questions**
- How do you currently register or consult the parts and spare parts associated with a machine in your work?
- What information do you consider essential when registering a part susceptible to damage in a machine?

**Task #1**
- Scenario: A new machine has just been added to the production area and you need to register its most vulnerable parts in the system to have a complete technical sheet. Then you must add the available spare parts for that machine.
- Instruction: Enter the maintenance module, select the assigned machine, register at least one part with a valid name and code, and add a spare part with quantity and minimum stock level.

**Post-task questions**
- Did you easily find where to register the machine's parts and spare parts?
- Did the confirmation or error messages clearly indicate the result of each action?
- Did you have difficulties associating a part or spare part to the machine? Which ones?

**Evaluation Criteria**

- 4 out of 5 users complete the registration of a part and a spare part correctly.
- 4 out of 5 users complete the task in less than 3 minutes.
- Less than 2 average errors per user during the task.

### Hypothesis #2: Maintenance Catalog Configuration
If maintenance causes and activities are created from a configuration module with well-labeled fields and clear validations, users will be able to complete the configuration without external assistance in less than 4 minutes.

**Previous questions**
- How do you currently classify the causes for which maintenance is performed (preventive, corrective, failure, etc.)?
- What data do you consider necessary when registering a maintenance activity?

**Task #2**
- Scenario: The maintenance team needs to structure the system catalog before starting to schedule activities. You must create a maintenance cause and then register an activity associated with it and a specific machine.
- Instruction: Create a new maintenance cause with name, code, and type. Then register a maintenance activity associating the created cause and an existing machine.

**Post-task questions**
- Was it clear to you how to create a cause and then link it to a maintenance activity?
- Did the system adequately inform you when you attempted an invalid action (for example, duplicate code)?
- Was there any field or form label that caused you confusion?

**Evaluation Criteria**

- 4 out of 5 users create the cause and the activity correctly without assistance.
- 4 out of 5 users complete the task in less than 4 minutes.
- 80% of users correctly identify the cause type field (Maintenance / Failure).

### Hypothesis #3: Maintenance Planning and Execution
If the maintenance scheduling flow, service order creation, and order closing are connected in a linear and visible way, users will be able to execute it from start to finish without getting lost between modules and in less than 5 minutes.


**Previous questions**
- How do you currently schedule and track the maintenance of the machines in your area?
- Do you use any system or tool to register maintenance work orders?


**Task #3**
- Scenario: The preventive maintenance date for a critical machine is approaching. You must schedule it in the system, create the corresponding service order, assign it to an available operator, and then close the order once the maintenance is finished.
- Instruction: Schedule a maintenance activity for the indicated date, verify that it appears in the calendar, create a service order from that schedule assigning an operator, and finally mark the order as completed.

**Post-task questions**
- Did the flow from scheduling the maintenance to closing the order feel logical and continuous?
- Did you easily find the scheduled maintenance calendar?
- Was there any step in the process where you did not know how to continue? Which one?


**Evaluation Criteria**
- 4 out of 5 users complete the full flow (schedule → order → close) correctly.
- 4 out of 5 users complete the task in less than 5 minutes.
- Less than 3 average wrong clicks per user during the full flow.


### Hypothesis #4: Monitoring and Traceability
If the maintenance history presents records in an ordered manner, with visible filters and highlighted operational indicators, users will be able to find the information they are looking for in less than 2 minutes and register an incident in the plant log without errors.

**Previous questions**
- How frequently do you need to consult the maintenance history of a specific machine?
- How do you currently report incidents or issues related to production machines?

**Task #4**
- Scenario: The production manager asks you to review the corrective maintenance history of a machine over the last 3 months and, additionally, register in the plant log a failure that occurred today requiring urgent maintenance. 
- Instruction: Access the maintenance history of the indicated machine, filter by corrective type and last quarter date range, review the operational indicators, and then register a new entry in the plant log indicating the failure and the type of maintenance required.

**Post-task questions**
- Did you find the filters and operational indicators intuitively?
- Was the plant log form clear regarding what information you needed to enter?
- Was the information presented in the history sufficient to respond to what was requested?

**Evaluation Criteria**
- 4 out of 5 users apply the filters correctly and reach the expected results.
- 4 out of 5 users complete the plant log entry in less than 2 minutes.
- 80% of users identify the operational indicators without needing to scroll down the page.

### Hypothesis #5: Alerts and Reports
If the configuration of automatic alerts (preventive, cost overrun, inactivity) and report generation are available from a centralized panel with clear options, users will configure them correctly in less than 3 minutes and generate an exportable report without assistance.

**Previous questions**
- Do you currently receive notifications or alerts related to equipment maintenance? Through what medium?
- What type of maintenance reports do you generate or consume most frequently in your role?

**Task #5**
- Scenario: The company wants to activate the alert system of the maintenance module. You must configure the advance days for preventive maintenance alerts, set the cost limit for cost overrun alerts, and generate a report of scheduled vs. executed activities for the last month for a specific machine.
- Instruction: Configure the preventive maintenance and cost overrun alert parameters from the configuration panel. Then generate an activity report filtering by a machine and the last month's range, and export it to Excel.

**Post-task questions**
- Was it easy to find where to configure each type of alert?
- Did the generated report contain the information you expected and in a comprehensible format?
- Would you trust these alerts to make maintenance decisions in your area?

**Evaluation Criteria**
- 4 out of 5 users configure at least two types of alerts correctly.
- 4 out of 5 users generate and export the report in less than 3 minutes.
-80% of users state that the exported report was comprehensible without needing additional instructions.


### Hypothesis #6: AI Assistant for Maintenance Guidance
If the AI chatbot is available as a visible widget in the maintenance module and responds in Spanish with step-by-step instructions, users will resolve their doubts about the system without contacting support in less than 2 minutes.

**Previous questions**
- When you have a doubt about how to use a system at work, what is your first action?
- Have you ever used a chatbot or virtual assistant in software tools? How was your experience?

**Task #6**
- Scenario: It is your first day using the maintenance module and you have several doubts about how to operate the system. You decide to use the integrated AI assistant to resolve them without needing to call technical support.
- Instruction: Open the chatbot from the maintenance module and ask it how to create a service order. Then ask a follow-up question about how to add a spare part to a machine. Finally, ask something outside the scope of the module (for example, how to process payroll) to observe how it responds.

**Post-task questions**
- Were the chatbot's responses clear and detailed enough to resolve your doubts?
- Did you find it easy to locate and start a conversation with the AI assistant?
- How would you rate the usefulness of the chatbot compared to contacting a colleague or technical support?

**Evaluation Criteria**
- 4 out of 5 users resolve their first two questions without resorting to external help.
- 4 out of 5 users receive a useful response in less than 5 seconds per query.
- 80% of users indicate that the instructions received were sufficient to complete the consulted action.

---

## SUS Questionnaire (System Usability Scale)
At the end of all tasks, each participant will complete the following questionnaire. They must rate each statement on a scale of 1 (Totally disagree) to 5 (Totally agree):
| # | Statement | Type |
|---|-----------|------|
| 1 | I would like to use this module frequently in my work. | Direct |
| 2 | I found the module unnecessarily complex. | Inverse |
| 3 | I consider the module easy to use. | Direct |
| 4 | I needed the help of another person to be able to use the module. | Inverse |
| 5 | The functionalities of the module were well integrated with each other. | Direct |
| 6 | I felt that the module had too many inconsistencies. | Inverse |
| 7 | I learned to use the module quickly. | Direct |
| 8 | I found the module cumbersome to use. | Inverse |
| 9 | I felt safe and confident using the module. | Direct |
| 10 | I needed to learn many new things before being able to use the module. | Inverse |


---
## 2. Automated Testing Strategy


## Maintenance Cause Management

| Functionality | Test Type | Justification |
|---|---|---|
| Create a cause with a unique code and valid fields *(happy path)* | Unit | The `saveCausa()` method contains its own duplicate validation logic (case-insensitive over the in-memory array). A unit test verifies that, given an existing array, no record is inserted when `cause_code` already exists, and one is inserted when it is new — without depending on network or UI. |
| Attempt to create a cause with a duplicate code *(alternative flow)* | Unit | Duplicate validation is centralized in the component (not in the API). A unit test simulates the array with existing records and verifies that `saveCausa()` rejects the insertion and triggers the error notification with the correct text. |
| Delete a cause with modal confirmation *(happy path)* | Scenarios | The deletion flow has two steps: open the confirmation modal and then confirm. A scenario describes this flow step by step, verifying that the cause disappears from the array only after `confirmDelete()` and not before. |
| Cancel deletion from the modal *(alternative flow)* | Scenarios | If the user closes the modal without confirming, the record must remain intact. The scenario verifies that on cancel, `deletingId` returns to `null` and the array does not change. |

---

## Operator Management

| Functionality | Test Type | Justification |
|---|---|---|
| Create an operator with all required fields *(happy path)* | Integration | `handleOperario(1)` builds the body and calls the HTTP service. An integration test mocks the HTTP service and verifies that the sent body contains `Nombre`, `Apellid`, `Cedula`, `Cargo`, `Entidad=304`, `Accion=1`, and that the response message is logged in `SidebarService`. |
| Attempt to create an operator without required fields *(alternative flow)* | Unit | The validation in `handleOperario()` is pure logic that checks `nombre` / `apellid` / `cedula` / `cargo` before calling the service. A unit test verifies that if any field is empty, `addLog` receives `'Complete todos los campos obligatorios'` and the service is not invoked. |
| Delete an operator loaded from the modal *(happy path)* | Integration | The complete flow is: select operator in modal (`onSelectOperario`) → `idOper` is loaded → `handleOperario(2)` sends the body with `IdOper` and `Accion=2`. The test verifies that the deletion body contains only `IdOper` and the authentication fields, with no form data. |
| Attempt to delete without selecting an operator *(alternative flow)* | Unit | If `idOper === null` and `handleOperario(2)` is called, it must log the warning and not invoke the service. The test verifies this guard in isolation. |
| Modal filters results by name / ID number / position *(happy path)* | Unit | The `filteredResults` getter applies filters over the in-memory `results` array. A unit test supplies test data and verifies that the multi-column filter returns only the records matching all active filters simultaneously. |
| Modal with empty API response *(alternative flow)* | Scenarios | If the API returns an empty array or error, the modal must display "No hay operarios registrados" and not throw exceptions. The scenario simulates an empty response and verifies the state of `results` and the absence of errors. |

---

## Maintenance Management (Master)

| Functionality | Test Type | Justification |
|---|---|---|
| Create maintenance with valid fields via API *(happy path)* | Integration | The component builds the body with `Entidad=301` and sends it to `/api/Query/Save`. The test mocks the service and verifies the complete body (including `TipoMant`, `tiempoDias`, `CodiMaqu`) and that the response message reaches the sidebar. |
| Attempt to save without completing required fields *(alternative flow)* | Unit | The validation uses explicit `null`/`undefined` checks before calling the service. The unit test verifies that with any empty field the warning is triggered and the service is not called. |
| Load maintenance from modal and edit *(happy path)* | Scenarios | The flow loads modal data into the form (`onSelectMaintenance`) and the user then modifies and saves it. The scenario verifies that the form fields exactly reflect the data of the selected item before saving. |
| Modal filters maintenance entries by multiple criteria *(alternative flow)* | Unit | `filteredResults` applies up to 6 simultaneous filters. The test verifies that with combined filters (e.g., type + machine code) only records satisfying both conditions appear. |

---

## Machine Parts (Machines, Equipment, and Locations)

| Functionality | Test Type | Justification |
|---|---|---|
| Create a machine part with valid data *(happy path)* | Integration | `handlePart(1)` builds the body with `Entidad=300` and calls the service. The integration test verifies that the body includes `CodiPart`, `NombreParte`, `idTipoParte`, `CodiMaqu`, and that `Accion=1` is present. |
| Attempt to create a part without `CodiMaqu` or `idTipoPart` *(alternative flow)* | Unit | Validation requires all 4 fields for action 1. The test verifies that without `CodiMaqu` or `idTipoPart`, the warning is logged and the service is not invoked. |
| Delete a loaded part *(happy path)* | Integration | Deletion only requires `CodiPart` and `CodiMaqu` (`Accion=2`). The test verifies that the deletion body does not include extra fields like `NombreParte` or `idTipoParte`. |
| Modal search with part code filter *(alternative flow)* | Unit | The modal's `filteredResults` filters by `CodiPart` case-insensitively. The test verifies that with a partial code filter, only results containing it appear. |

---

## Service Orders

| Functionality | Test Type | Justification |
|---|---|---|
| Create an order with valid spare parts and operators *(happy path)* | E2E | The complete flow involves form, dynamic arrays, cross-validation (spare parts with `cantid > 0`, operators with `id > 0`), and the API call with `Entidad=303`. An E2E test guarantees that the entire integration works end-to-end, including the state update in the sidebar. |
| Attempt to create an order with a spare part missing quantity *(alternative flow)* | Unit | Spare parts validation uses `.every(r => r.cantid > 0)`. The unit test supplies an array with a spare part of `cantid=0` or `null` and verifies that `handleOrder(1)` does not call the service and logs the correct warning. |
| State flow: create → activate → pause → finalize *(happy path)* | Scenarios | The state machine updates `idEsta` locally and optimistically after each API call. The scenario verifies the sequence: action 1 (create) → action 7 (activate, `idEsta=2`) → action 4 (pause, `idEsta=3`) → action 6 (finalize, `idEsta=4`), confirming that each transition updates `nombreEstado` correctly. |
| Attempt action without an order code *(alternative flow)* | Unit | The first guard in `handleOrder()` checks that `codiOrdMaqu` is not empty before any other validation. The test verifies that with an empty field, the `'Ingrese el código de la orden'` warning is logged and no action proceeds. |
| Load order from modal and view status in banner *(happy path)* | Scenarios | `onSelectOrder()` maps item data to the form including `idEsta` and `nombreEstado`, which control the colored banner and available buttons. The scenario verifies that when selecting an order in state 2 (Active), the Pause, Finalize, and Cancel buttons are shown — and not the Create button. |
| Dates correctly converted to ISO before sending *(alternative flow)* | Unit | The conversion `new Date(fechaInicio).toISOString()` may produce unexpected results with malformed strings. The test verifies that given a valid `datetime-local` string the conversion produces a correct ISO 8601 value, and that with an empty string `null` is sent without throwing exceptions. |
| Dynamic arrays of spare parts and operators *(happy path)* | Unit | `addRepuesto()`, `removeRepuesto()`, `addOperario()`, and `removeOperario()` manipulate arrays with a minimum-of-1-element constraint. Unit tests verify that adding increases the array, that removing works correctly, and that the last element of each array cannot be removed. |

---

## Cross-Cutting Test — Sidebar Service

| Functionality | Test Type | Justification |
|---|---|---|
| All components log messages to `SidebarService` *(happy path)* | Integration | `SidebarService.addLog()` is the user feedback channel for every operation (success and error). The integration test verifies that after each API call (success and error callback), `addLog` is invoked with a non-empty message, guaranteeing the user always receives feedback. |
| `SidebarService` accumulates logs correctly *(alternative flow)* | Unit | The service uses `BehaviorSubject` and concatenates messages. The test verifies that multiple `addLog()` calls accumulate messages in order, and that `clearLogs()` clears the state completely without leaving previous messages. |

---

## AI Chatbot — ERP Virtual Assistant (`ml_service`)

| Functionality | Test Type | Justification |
|---|---|---|
| `POST /chat` endpoint returns a response for a valid message *(happy path)* | Integration | `get_chat_response()` integrates three layers: ChromaDB for retrieving relevant context, conversation history by `session_id`, and a call to GROQ (`llama-3.3-70b`). An integration test mocks the GROQ client and verifies that, given a valid message, the endpoint returns a `ChatResponse` with a non-empty `response` and the same `session_id` sent (or a new one if none was sent). |
| `POST /chat` generates a new `session_id` if none is provided *(alternative flow)* | Unit | If `ChatRequest.session_id` is `None`, the code generates a UUID with `uuid.uuid4()`. The test verifies that the response includes a `session_id` with a valid UUID format and that it differs across independent calls. |
| Conversation history is preserved per `session_id` *(happy path)* | Scenarios | `conversation_histories` stores messages in memory per session. The scenario sends two messages with the same `session_id` and verifies that on the second call the history includes the previous message, enabling coherent contextual responses. |
| Different sessions have independent histories *(alternative flow)* | Unit | Two different `session_id` values must not share history. The test calls `get_chat_response()` with `session_id='A'` and then with `session_id='B'`, and verifies that `conversation_histories['B']` does not contain messages from session A. |
| `get_relevant_context` returns chunks from the most relevant document *(happy path)* | Integration | `get_relevant_context()` queries ChromaDB with `n_results=3`. The integration test indexes a known test document and verifies that the function returns a non-empty string containing text from the indexed document when queried with a related question. |
| `get_relevant_context` returns an empty string if the collection has no documents *(alternative flow)* | Unit | If `results["documents"][0]` is empty (collection without data), the function must return an empty string without throwing exceptions. The test mocks `collection.query()` to return `{"documents": [[]]}` and verifies that the result is `""` and that the system prompt is built without errors. |
| `load_documents` loads and splits `.md` files correctly *(happy path)* | Unit | `load_documents()` reads `.md` files from the `docs/` directory and splits them by double paragraphs (`\n\n`). The test creates a temporary `.md` file with known content and verifies that the result is a list of dicts with the keys `id`, `text`, and `source`, and that the text of each chunk is not empty. |
| `ingest` skips re-indexing if chunks already exist *(alternative flow)* | Scenarios | `ingest()` checks if IDs already exist in the collection and skips indexing to avoid duplicating data. The scenario calls `ingest()` twice on the same collection and verifies that `collection.add()` is invoked only on the first call, and that the second returns the collection unmodified. |
| `GET /health` endpoint responds with status `ok` *(happy path)* | Integration | The health endpoint is critical so Docker and the orchestrator can detect whether the service is alive. The test uses FastAPI's `TestClient` and verifies that `GET /health` returns HTTP 200 with body `{"status": "ok"}`. |
| `POST /chat` with an empty message does not crash the service *(alternative flow)* | Scenarios | An empty message (`""`) is technically valid per the Pydantic model but may cause unexpected behavior in ChromaDB or GROQ. The scenario sends `message=""` and verifies that the endpoint returns HTTP 200 (or 422 if validation is added) without throwing an uncontrolled exception that brings the service down. |

## 3. Conclusion

This testing strategy ensures:

- High-quality software delivery
- Alignment with real user workflows
- Strong validation of both logic and usability
- Scalability for future ERP modules