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

## 1. Usability Testing Protocol (Sprint 3 Planning)

### 1.1 Objective

To evaluate how easily end users (maintenance technicians, supervisors, and administrators) can interact with the Maintenance Module to perform real operational tasks.

---

### 1.2 Target Users

- Maintenance technicians
- Production supervisors
- Administrative staff

---

### 1.3 Test Tasks

The following tasks represent real user goals within the system:

- Register a new machine (technical data sheet)
- Define vulnerable parts of a machine
- Register spare parts associated with a machine
- Record a maintenance event (failure or preventive)
- Consult maintenance history of a machine
- Verify spare part availability (integration with Inventory)
- Schedule a preventive maintenance activity

---

### 1.4 Hypotheses

- Users will be able to register a machine without external assistance.
- Users will correctly associate spare parts with machines.
- Users will complete maintenance records without confusion.
- Users will understand the relationship between maintenance and inventory data.
- Preventive maintenance scheduling will be intuitive for supervisors.

---

### 1.5 Research Questions

- Are users able to complete tasks without guidance?
- Do users understand the difference between master data and transactions?
- Is the navigation between modules (Maintenance ↔ Inventory) clear?
- Do users make critical errors during task execution?
- Is the system perceived as efficient and easy to use?

---

### 1.6 Evaluation Metrics

- Task completion rate (%)
- Time on task (seconds/minutes)
- Error rate (number of mistakes per task)
- User satisfaction (scale 1–5)
- Number of assists required

---

## 2. Automated Testing Strategy

### 2.1 Objective

Ensure the quality, reliability, and correctness of the Maintenance Module through automated tests aligned with system functionalities and user stories.

---

### 2.2 Testing Principles

- Each functionality must have **at least two automated tests**:
  - ✅ Happy path
  - ⚠️ Alternative or edge case
- Tests must align with acceptance criteria.
- Automated tests complement (not replace) usability testing.

---

### 2.3 Testing Coverage by Functionality

#### 2.3.1 Machine Registration (Master Data)

- **Test Type:** Unit + Integration
- **Justification:**  
  Unit tests validate field validation logic. Integration tests ensure correct persistence in the database.

---

#### 2.3.2 Vulnerable Parts Management

- **Test Type:** Unit + Scenario
- **Justification:**  
  Unit tests validate business rules. Scenario tests validate correct association between machines and parts.

---

#### 2.3.3 Spare Parts Management (Integration with Inventory)

- **Test Type:** Integration + E2E
- **Justification:**  
  Requires validation of communication between Maintenance and Inventory modules and full workflow validation.

---

#### 2.3.4 Maintenance Record (Transactions)

- **Test Type:** Scenario + E2E
- **Justification:**  
  Validates real workflows such as failure logging and preventive maintenance execution.

---

#### 2.3.5 Maintenance History Query

- **Test Type:** Unit + Golden Test
- **Justification:**  
  Ensures consistent data retrieval and correctness of historical records.

---

#### 2.3.6 Preventive Maintenance Scheduling

- **Test Type:** Scenario + Performance
- **Justification:**  
  Scenario tests validate scheduling logic. Performance tests ensure scalability when handling multiple machines.

---

### 2.4 Example Test Cases

<html>
<body>
<!--StartFragment--><html><head></head><body>
Functionality | Test Type | Justification
-- | -- | --
US1 – Maintenance Scheduling (Happy Path): Create a schedule with all valid fields | E2E | Validates the complete flow from the form to the confirmation, including the API call and the appearance of the new record in the list.
US1 – Maintenance Scheduling (Alternative Flow): Attempt to save with required fields left empty | Scenario | Verifies that the system blocks the save action and displays validation messages without calling the API.
US2 – Operator Management (Happy Path): Create an operator with valid data | Integration | Confirms that the component builds the correct request body and that the SaveEntity call with Entity 304, Action 1 succeeds, with the record appearing in the search results.
US2 – Operator Management (Alternative Flow): Attempt to create an operator with a duplicate ID number | Scenario | Verifies that the stored procedure rejects the insertion and that the error message is displayed in the sidebar without creating duplicate records in the database.
US3 – Delete and Edit Maintenance Activities (Happy Path): Edit an existing maintenance activity | Unit | Tests that the component correctly maps the form fields into the service payload before sending it.
US3 – Delete and Edit Maintenance Activities (Alternative Flow): Delete an activity with active dependencies | Scenario | Verifies that the dependency guard blocks the deletion and displays the warning modal with the correct dependency count.
US4 – Create Service Order (Happy Path): Create an order with all valid fields | E2E | Validates the complete flow: form submission, confirmation modal, API call with Entity 303, Action 1, and the new order appearing in the active orders list.
US4 – Create Service Order (Alternative Flow): Create an order with an expired token | Scenario | Verifies that when the API returns Invalid Token, the system displays a session expired warning and does not save the order.
US5 – Delete and Edit Maintenance Causes (Happy Path): Delete a cause with no active dependencies | Integration | Confirms that the service call with Action 3 deletes the record and that the local list is updated correctly.
US5 – Delete and Edit Maintenance Causes (Alternative Flow): Delete a cause that has active schedules | Scenario | Verifies that the component detects dependencies in localStorage and blocks the deletion, showing the informational modal with the correct count.
US6 – Add and Search Maintenance Activities (Happy Path): Search activities using machine and date filters | Unit | Tests that the computed filteredList returns only the records that match all applied filters simultaneously.
US6 – Add and Search Maintenance Activities (Alternative Flow): Search with no matching results | Scenario | Verifies that when no records match, the empty state is displayed correctly and no component errors occur.
US7 – Complete Active Service Order (Happy Path): Complete an order in Pending status | E2E | Validates the complete flow: selecting an active order, confirming the modal, API call with Action 2, status changed to Completed, endDate recorded, and the order moved to history.
US7 – Complete Active Service Order (Alternative Flow): Attempt to complete an order that is already completed | Scenario | Verifies that the complete button does not appear in the History view and that the status cannot return to Active.
Cross-Cutting Test: Created operator can be used in a service order | Integration | Verifies that an operator saved with Entity 304 can be retrieved through CodiCons Operar and that its IdOper can be used in a service order without errors.
Shared Search Modal Pattern: Filter by multiple columns in the modal | Unit | Tests that the filteredResults getter correctly filters by multiple columns simultaneously and that the select event emits the full object to the parent component.

</body></html><!--EndFragment-->
</body>
</html>

---

### 2.5 Tools (Suggested)

- Backend: Jest / PyTest / Google Test (depending on stack)
- Integration: Postman / Supertest
- E2E: Cypress / Playwright
- Performance: k6 / JMeter

---

### 2.6 Alignment with ERP Architecture

The testing strategy follows the ERP modular architecture:

- Master Data → Unit + Integration tests
- Transactions → Scenario + E2E tests
- Cross-module features → Integration + E2E

This ensures consistency with the SizeSoft ERP design philosophy.

---

## 3. Conclusion

This testing strategy ensures:

- High-quality software delivery
- Alignment with real user workflows
- Strong validation of both logic and usability
- Scalability for future ERP modules