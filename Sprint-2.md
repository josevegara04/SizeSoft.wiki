### Bussines Case
---
### Operatión Budget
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

### Fixed Cost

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

### Variable Costs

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

# Risk Inventory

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

# Probability and Impact Matrix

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

# Risk Mitigation Actions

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

# RACI Matrix – Risk Management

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

# RACI Legend

- **R (Responsible):** Performs the task  
- **A (Accountable):** Ultimately accountable for completion  
- **C (Consulted):** Provides input and expertise  
- **I (Informed):** Kept updated on progress  

---

**Risk Management Version:** 1.0  
**Last Updated:** March 2026