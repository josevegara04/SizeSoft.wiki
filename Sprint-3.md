# User Manual — SizeSoft

**Version:** Sprint 3 — Final Product  
**Intended for:** Product Owner, plant managers, maintenance supervisors, operators, auditors, and system administrators.

---

## 1. Introduction

SizeSoft is an ERP system focused on industrial maintenance management. This manual describes step by step how to use the Maintenance Module, which includes the administration of base catalogs (machines, parts, spare parts, operators, activities, causes, and maintenance types) and daily operation through schedules, service orders, maintenance transactions, and the plant logbook. The purpose of this manual is to serve as a single reference guide for the final client, so that any user, even without prior technical knowledge, can log in, configure the base information, and operate the complete maintenance cycle.

### 1.1 User Profiles

- **Administrator:** configures the master data (machines, parts, spare parts, operators, activities, causes, and types). This is the first role that must use the system.
- **Supervisor / Plant Manager:** defines maintenance schedules, creates and supervises service orders, and assigns activities and causes to each maintenance process.
- **Operator / Technician:** checks assigned orders, performs activities, and records updates or incidents.
- **Auditor:** reviews the Plant Logbook to verify the traceability of actions performed in the system.

### 1.2 Technical Requirements

- Modern browser: Google Chrome, Microsoft Edge, or Mozilla Firefox in recent versions.
- Stable internet connection.
- Recommended screen resolution: 1366 × 768 or higher.
- Cookies enabled, since the session is maintained through a signed cookie by company and user.

---

## 2. System Access

### 2.1 Login

1. Open the browser and access the cloud deployment URL. The link is published in the repository’s `README.md` file and in the project Wiki.
2. The system automatically redirects you to the Login screen.
3. Fill in the fields:
   - **Company:** code of up to four characters assigned to your organization. The system automatically converts it to uppercase.
   - **User:** user code assigned by the administrator. Login by QR code is also accepted; in that case, the field is prefilled with the prefix `QRCode=`.
   - **Password:** personal password of up to twenty characters.
   - **Security Code:** only appears when the user has active sessions or after several failed login attempts.
4. Click the **Login** button or press **Enter** while in the Password field.

If the data is incorrect, the system displays the message `"Validating your login data, please wait..."` followed by the error detail. After several failed attempts, a security code is requested and a three-minute countdown starts before allowing new attempts.

After a successful login, the system validates the validity of the digital certificate and the license. If the license has expired, the application automatically logs out and displays the corresponding message; in that case, the administrator must be contacted. If everything is correct, the user is redirected to the Maintenance Module and the default screen displayed is Master Data, Machines, Equipment, and Locations.

### 2.2 Log Out

In the top bar, next to the username, click the **Log Out** button. The session closes and the system returns to the Login screen.

---

## 3. General Structure of the Application

The main screen is divided into three areas:

- **Top Bar (Navbar):** located at the top, it contains the logo, the title `"SizeSoft ERP"`, the dropdown menus **Master Data** and **Transactions**, the current username, and the **Log Out** button.
- **Workspace (center):** occupies most of the screen and displays the form or list corresponding to the selected menu option.
- **Right Side Panel:** by default, it displays the system message history (save notifications, errors, validations). It includes a question mark button that opens the AI Assistant (SizeSoft chatbot).

The **Master Data** menu contains the following options: Machines, Equipment and Locations; Spare Parts; Maintenance Causes; Maintenance Activities; Maintenance; Operators; and Maintenance Types.

The **Transactions** menu contains: Maintenance Scheduling; Service Orders; Maintenance; and Plant Logbook.

---

## 4. MASTER DATA Module

Master data refers to the base information catalogs that support the entire operation. Before using transactions, the administrator must complete them in the recommended order: first Machines and Parts, then Spare Parts, then Operators, then Activities and Causes, and finally the Maintenance templates.

### 4.1 Machines, Equipment, and Locations (Machine Parts)

**Path:** Master Data → Machines, Equipment, and Locations → Parts List

This option allows users to register the parts that make up each machine, such as filters, motors, or sensors. The fields are: Part Code (for example `A001`), Machine Code (for example `M001`), Part Type (numeric value), and Part Name (for example `Oil filter`).

Available actions: the magnifying glass button opens a modal with the list of existing parts to consult or select them; the **Save** button creates or updates the part; the **Delete** button deletes the selected part.

To create a part, fill in the four fields, click **Save**, and verify the confirmation message in the right side panel.

### 4.2 Spare Parts

**Path:** Master Data → Spare Parts

This option manages the base spare parts inventory and associates spare parts with registered parts. The required fields are: Spare Part ID (numeric, for example `9101`), Part Code (for example `PM100-ROD-01`), and Quantity (integer with a minimum value of 1). The Part Name field is read-only and is automatically loaded when searched.

Actions: the **Search spare part** button, located in the header, opens the modal with all existing spare parts; the **Search part** button, next to the Part Code field, displays an inline selector with search by code or name; the **Clear** button empties the form; the **Create Spare Part** button is visible when registering a new one; the **Save Changes** and **Delete** buttons are visible when editing an existing spare part, at which point the label `"Editing #ID"` is displayed.

Recommended flow: click **Search spare part** if you are going to edit an existing one, or fill in the fields if it is a new one; use **Search part** to associate it with an already registered part; click **Create Spare Part** or **Save Changes**.

### 4.3 Maintenance Causes

**Path:** Master Data → Maintenance Causes

This option registers the reasons why maintenance is performed. The required fields are: Code (for example `CM-001`), Name (for example `Wear due to use`), and Type, which can be `Maintenance` or `Failure`.

The screen includes a search box at the top to filter existing causes by name or code, a form to register or edit a cause, and a notification system at the top of the screen that displays success or error messages and can be closed with the X.

### 4.4 Maintenance Activities

**Path:** Master Data → Maintenance Activities

Catalog of specific tasks (for example lubricating, calibrating, replacing a filter) that are later assigned to a maintenance process from the corresponding transaction. The fields are: Activity ID (numeric, for example `1`), Activity Code (for example `LUBRICARR`), Activity Name (for example `Lubricate components`), Description (for example `Apply lubricant to moving parts`), Maintenance Type (`Preventive`, `Corrective`, or `Reactive`), and Status (`Active` or `Inactive`).

Actions: the **Search activities** button in the header opens the modal with existing activities; **Clear** resets the form; **Save** is used when creating a new activity; **Save Changes** and **Delete** are displayed when editing an existing activity.

### 4.5 Maintenance (templates)

**Path:** Master Data → Maintenance

This option defines maintenance templates applicable to a machine. These templates are used in Scheduling and in Service Orders. The fields are: Maintenance ID (for example `MT001`), Name (for example `Preventive Maintenance`), Description (for example `Periodic parts replacement`), Machine Code (for example `M001`), Time in days (recommended frequency, for example `30`), and Maintenance Type (`Preventive`, `Reactive`, or `Corrective`).

Actions: the magnifying glass opens the maintenance modal; **Save** registers or updates the template; **Delete** deletes the template.

### 4.6 Operators

**Path:** Master Data → Operators

Registration of the technical personnel authorized to perform maintenance tasks. The required fields are First Name, Last Name, ID Number, and Job Title. The optional fields are Specialty, Phone, and Email. The Status field allows the operator to be marked as `Active` or `Inactive`.

Actions: **Search operator** opens the list of existing operators; **Clear** empties the form; **Save** registers or updates; **Delete** deletes the operator. Instead of deleting an operator who no longer works for the company, it is recommended to change the status to Inactive in order to preserve the historical record.

### 4.7 Maintenance Types

**Path:** Master Data → Maintenance Types

Classification catalog. In this version, types are handled as fixed values within the Maintenance, Activities, and Service Orders forms, so no additional configuration is required. The available values are: Preventive (planned maintenance, periodic routines), Corrective (repair of an identified failure), and Reactive (immediate response to a failure detected during operation).

---

## 5. TRANSACTIONS Module

Transactions represent the daily operational cycle of maintenance. They are executed using the information previously configured in the master data.

### 5.1 Maintenance Scheduling

**Path:** Transactions → Maintenance Scheduling

This option allows users to create the preventive maintenance schedule based on the templates registered in the Maintenance master data. The fields are: Schedule ID (automatically assigned when saving and read-only), Maintenance ID (required, reference to the master data), Start Date (required, first execution), Frequency in days (required, how often it repeats, for example `30`), Last Date (date of the last maintenance performed), Next Date (automatically calculated based on Start Date and Frequency, read-only), and Status (`Active` or `Inactive`).

Below the form, a read-only summary block is displayed with the linked maintenance information: Name, Machine Code, Type, Base Cycle, and Description.

Actions: the **Search schedule** button in the header opens the modal with existing schedules; **Clear** empties the form; **Create Schedule** or **Save Changes** appears depending on whether it is a new or existing schedule; the **Create service order** button, available when a schedule is loaded, takes the user directly to the Service Orders form with prefilled data; **Delete** deletes the schedule.

Recommended flow: fill in Maintenance ID, Start Date, and Frequency, verify the Next Date calculated by the system, and click **Create Schedule**. When the scheduled date arrives, open the schedule and click **Create service order** to generate the order with the data already loaded.

### 5.2 Service Orders

**Path:** Transactions → Service Orders

This is the central transaction of the module and represents a specific intervention on a machine. The header contains: Order Code (required, for example `ORD-001`), Machine Code (required, with a **Search machine** button that displays an inline selector), Start Date (required, in date and time format), End Date (optional, in date and time format), Maintenance Type (required: `Preventive`, `Corrective`, or `Reactive`), and Maintenance ID (required, reference to the master template).

Above the form, two context banners appear: the first displays the current status of the order with a different color depending on the status; the second appears only when the order comes from a schedule and indicates `"Order based on schedule #N - Name"`.

The Spare Parts section contains a table with the columns Spare Part ID, Spare Part Name (read-only), and Quantity. The **Add spare part** button adds a row to the table; the **Search** button inside each row displays an inline selector to filter spare parts by ID or name; the X button removes the corresponding row. The table must always have at least one row.

The Operators section contains the list of operators assigned to the order. The **Add operator** button adds a new slot; the **Search** button displays an inline selector to locate operators by ID or name; the X button removes the operator.

The available actions change depending on the order status. When it is a new unsaved order, only the **Create Order** button appears. In Created status (1), the available actions are **Save Changes**, **Activate**, and **Delete**. In Active status (2), **Pause**, **Finish**, and **Cancel** appear. In Paused status (3), **Save Changes**, **Activate**, and **Cancel** are available. In Cancelled status (5), only **Delete** is displayed. The **Clear** button empties the form to start a new order, and the **Search order** button in the header opens the modal with existing orders.

Recommended flow: click **Search order** if you are going to modify an existing order, or enter a new code; use **Search machine** to associate the machine; complete the header fields; add the required spare parts and operators using their respective selectors; click **Create Order**. When the intervention begins, click **Activate**. If the intervention is temporarily interrupted, click **Pause**, and to resume it, click **Activate** again. When the intervention is completed, click **Finish**.

### 5.3 Maintenance Transaction

**Path:** Transactions → Maintenance

This option allows users to assign activities and causes to an existing maintenance process, defining the operational detail of its execution. The screen is divided into three blocks.

The first block, Maintenance, is read-only. The user selects the maintenance process to configure by clicking the **Search maintenance** button in the header, which opens a modal with details. Once selected, the system automatically loads the ID, Machine Code, Maintenance Type, Base Frequency, and Description. At the top of the block, a label `"Maintenance #ID"` appears, indicating the active selection.

The second block, Activities, allows multiple activity assignments. The table contains the columns Activity Name (with a magnifying glass selector per row that opens the Activities master modal), Code (read-only), Order (numeric, defines the execution sequence), Time in minutes (estimated duration), Mandatory (checkbox), Type (inherited), Description (inherited), Active (Yes or No label), and the action column to remove the row. The **Add activity** button adds a row, and the `"N selected"` counter shows the total. The table must keep at least one row.

The third block, Causes, allows multiple cause assignments with a similar structure. The table contains Cause Name (with a magnifying glass per row), Code, Type, Description, Active, and the action to remove the row. The **Add cause** button adds a row, and the `"N selected"` counter shows the total.

Actions: **Clear** resets the entire screen; **Save assignment** is used when it is a new assignment, while **Save changes** appears when editing an existing assignment.

Recommended flow: click **Search maintenance** and select the maintenance process you want to configure; in the Activities table, add as many rows as necessary, selecting each activity with the magnifying glass and ordering them using the Order field; mark Mandatory when the activity cannot be skipped; in the Causes table, add the associated causes; finally, click **Save assignment**.

### 5.4 Plant Logbook

**Path:** Transactions → Plant Logbook

This is a read-only view that shows the chronological history of actions executed by module users for auditing and traceability purposes. The table has the columns Date (in dd/MM/yyyy HH:mm format), User Code, User Name, Module from which the action was executed, Action (operation type), and Message (operation detail).

The **Refresh** button, located at the top right of the table, reloads the list from the server. While loading, the system displays the message `"Loading logbook..."`. If an error occurs, it is displayed inline above the table. This view should be checked periodically to review who executed each critical operation, when, and from which module.

---

## 6. Side Panel: Messages and AI Assistant

The right side panel has two functions. By default, it displays the system message history (operations performed, errors, validations), updated in real time. When the question mark button is clicked, the SizeSoft AI Assistant opens, an integrated chatbot where users can ask questions in natural language, for example, `"How do I create a service order?"`. The user writes the question in the lower text box, clicks the send button or presses Enter, and the assistant responds in Markdown format (bold text, lists, links). While processing the response, an indicator with three dots is displayed. The assistant consults a product knowledge base and helps solve operational questions without leaving the application. To return to the message view, simply click the question mark button again.

---

## 7. System Notifications and Messages

The system uses three types of notifications. Success notifications confirm that an operation was completed correctly. Error notifications indicate that data is missing or that a problem occurred, and they always include the message detail. Informational notifications appear in the right side panel and remain registered in the history. Any floating notification can be closed with the X button.

---

## 8. Frequently Asked Questions

**What happens if I forget my password?** Contact the system administrator. For security reasons, passwords cannot be recovered from the Login screen.

**A Security Code field appeared. What should I do?** It appears after several failed attempts or when there are active sessions. Request the code from the administrator. You have three minutes before it expires, according to the countdown shown on the screen.

**What is the Company field in the login used for?** It identifies the company within the multi-company ERP. Use the four-character code assigned to your organization.

**I created an order but want to change the machine. Can I do it?** Yes, as long as the order is in Created status (1) or Paused status (3). Use the Search machine button to change it and then click Save Changes. An Active order should not be modified; it must be paused first.

**Why does a spare part not appear when creating the order?** Verify that the spare part exists in Master Data, Spare Parts, and that the Spare Part ID is correct. Use the inline Search selector to confirm its existence.

**I went from a schedule to Create Service Order. Is the relationship saved?** Yes. The order will display a banner `"Order based on schedule #N"` and the fields will be prefilled automatically.

**How do I delete an operator who no longer works for the company?** The recommended action is to change their Status to Inactive instead of deleting them, in order to preserve the maintenance history in which they participated.

**Does the application work on mobile phones?** It is optimized for desktop use. It can be used on tablets; on mobile phones, the experience is limited.

# 9. Project Feasibility

## Feasibility Analysis

The feasibility of the **SizeSoft Maintenance Module** is evaluated from two main perspectives: **technical feasibility** and **economic feasibility**, based on the information presented in previous sections.

---

### 9.1 Technical Feasibility

The project is technically viable because:

- The module is developed as part of the existing **SizeSoft ERP architecture**, following the same **Master Data + Transactions structure**, which reduces complexity and development risk.
- The required technologies (web development, relational databases, APIs, and cloud infrastructure) are **standard, mature, and widely available**.
- The development team (5 members) has the necessary capabilities to implement:
  - Backend logic for maintenance processes  
  - Frontend interfaces for user interaction  
  - Database design and management  
  - Integration with existing ERP modules  

Additionally, the use of **cloud services (AWS, Azure, or DigitalOcean)** enables scalable deployment without requiring high upfront infrastructure investment.

---

### 9.2 Development Timeline

The project requires an estimated **4 to 6 months of development**, which is consistent with the scope of building a new ERP module.

| Phase | Duration |
|------|----------|
| Requirements Analysis & Design | 3–4 weeks |
| Core Development | 8–10 weeks |
| Integration with ERP Modules | 3–4 weeks |
| Testing & QA | 2–3 weeks |
| Deployment & Initial Setup | 1–2 weeks |

This timeline is realistic for a **5-member team working under an Agile/Scrum methodology**, allowing iterative delivery and continuous validation.

---

### 9.3 Economic Feasibility

The project is economically viable due to a **balanced cost structure** and **scalable revenue model**, aligned with typical SaaS ERP solutions in Colombia.

---

### 9.4 Cost Structure Justification

#### Fixed Costs (≈ 6,350,000 COP/month)

These costs ensure the system operates continuously, regardless of the number of clients:

- Cloud infrastructure (baseline environment)
- Core maintenance developer
- Administrative and operational support
- Software tools and licenses
- Office / utilities

These costs are **controlled and relatively low**, reducing financial risk in early stages.

---

#### Variable Costs (per client)

These costs scale proportionally with the number of customers:

| Item | Cost per Client (COP) |
|------|----------------------:|
| Cloud Storage / Database Usage | 50,000 |
| Transactional Infrastructure Usage | 50,000 |
| **TOTAL VARIABLE COST PER CLIENT** | **100,000 COP** |

This model ensures:

- Costs increase **only when revenue increases**
- High scalability
- Strong margin potential as the client base grows

---

### 9.5 Revenue Model

The module generates revenue primarily through a **subscription-based model (SaaS)**.

#### Individual Subscription
- Price per user: **500,000 COP/month**

#### Multi-User (Enterprise) Subscription
- Discounted price for companies purchasing multiple users
- Example:
  - 5–10 users → **450,000 COP per user/month**
  - 10+ users → **400,000 COP per user/month**

This model allows:

- Flexibility for small and medium companies  
- Scalability for larger organizations  
- Incentives for bulk adoption within client companies  

---

### 9.6 Break-even Perspective

Fixed costs: **6,350,000 COP/month**  
Average revenue per user (conservative): **450,000 COP/month**  
Variable cost per user: **100,000 COP/month**  

Contribution margin per user:

→ **450,000 – 100,000 = 350,000 COP**

Break-even point:

→ **6,350,000 / 350,000 ≈ 18 users**

This means:

- The project reaches break-even with approximately **18 active users**
- If companies purchase multiple users, fewer clients are needed (e.g., 3–5 companies with multiple licenses)

After this point:

- Each additional user generates significant profit margin
- The model becomes increasingly scalable and sustainable

---

### 9.7 Cost-Benefit Value

For client companies:

- Reduction in machine downtime  
- Improved preventive maintenance planning  
- Better control of spare parts and assets  
- Increased operational efficiency  

For SizeSoft:

- New recurring revenue stream  
- Expansion of ERP product portfolio  
- Increased competitiveness in the industrial software market  

---

## Conclusion

Based on the technical and economic analysis, the **SizeSoft Maintenance Module is a viable project**.

- **Technically**, it leverages an existing ERP architecture and proven technologies.  
- **Economically**, it presents a sustainable model with:
  - Low fixed costs  
  - Scalable variable costs  
  - Flexible pricing strategy  
  - Achievable break-even point  

Overall, the project demonstrates a **strong balance between investment, operational costs, and revenue potential**, making it a feasible and strategic initiative within the SizeSoft ERP ecosystem.



# Usability Testing — ERP SizeSoft Maintenance Module

### Participants
Usability tests were conducted with 2 participants representing the profiles defined in the protocol:

- Sara Forero Escobar — Profile: Maintenance Technician
- Adriana Zapata — Profile: Production Operator

Due to availability and time constraints, the tests were carried out with 2 of the 5 participants originally planned in the Sprint 2 protocol.

### Hypotheses and Tasks Evaluated
- Hypothesis 1 — Machine and Parts Catalog Management
If the registration and consultation of a machine's parts and spare parts is organized in a clear technical sheet with visible validations, users will be able to complete the registration without errors and in less than 3 minutes.
Task: Enter the maintenance module, select the assigned machine, register at least one part with a valid name and code, and add a spare part with quantity and minimum stock level.
Participants evaluated: Sara Forero Escobar, Adriana Zapata.
Results: Both participants completed the task without errors. Sara found the functionality without difficulty. Adriana highlighted that the interface is very good, but noted that since it is highly customized, users need to know the codes for each spare part or machine well. Both indicated that confirmation messages were clear and they had no difficulties associating parts or spare parts to the machine.

- Hypothesis 3 — Maintenance Planning and Execution
If the maintenance scheduling flow, service order creation, and order closing are connected in a linear and visible way, users will be able to execute it from start to finish without getting lost between modules and in less than 5 minutes.
Task: Schedule a maintenance activity for the indicated date, verify that it appears in the calendar, create a service order assigning an operator, and mark the order as completed.
Participant evaluated: Sara Forero Escobar.
Results: The participant completed the full flow without issues. She indicated that the flow from scheduling to closing the order felt logical and continuous, she easily found the maintenance calendar, and there was no step where she did not know how to continue.

- Hypothesis 4 — Monitoring and Traceability
If the maintenance history presents records in an ordered manner, with visible filters and highlighted operational indicators, users will be able to find the information in less than 2 minutes and register an incident in the plant log without errors.
Task: Access the maintenance history of a machine, filter by corrective type and last quarter date range, review the operational indicators, and register a new entry in the plant log.
Participants evaluated: Sara Forero Escobar, Adriana Zapata.
Results: Both participants found the filters and operational indicators intuitively. Sara commented that she liked the idea of being able to see everything she has done. Adriana confirmed that the plant log form was clear. Both considered that the information presented was sufficient to respond to what was requested.

### Evidence
Screen recordings made with OBS Studio, observation forms, and SUS questionnaires are available in the following Drive folder:
https://drive.google.com/drive/folders/1nyGjVMB9vSxe1h6rlE12lkVAob0J9Yt_?usp=sharing
### SUS(System Usability Scale) Questionnaire Results
| Question | Sara | Adriana |
|----------|------|---------|
| 1. I would like to use this module frequently | 5 | 5 |
| 2. I found the module unnecessarily complex | 1 | 2 |
| 3. I consider the module easy to use | 5 | 5 |
| 4. I needed the help of another person | 3 | 1 |
| 5. The functionalities were well integrated | 5 | — |
| 6. I felt too many inconsistencies | 1 | 5 |
| 7. I learned to use the module quickly | 5 | 5 |
| 8. I found the module cumbersome | 1 | 1 |
| 9. I felt safe and confident | 5 | 5 |
| 10. I needed to learn many new things | 3 | 1 |

### Conclusions
The usability tests yielded positive results for the three hypotheses evaluated. The main findings are:
- Positive aspects: The module presents an intuitive interface that allowed both participants to complete the tasks without significant errors. The maintenance planning and execution flow was perceived as logical and continuous. Filters, indicators, and the plant log were easy to find and use. Confirmation and error messages were clear for the users.
- Improvement opportunities: Adriana noted that since the system is highly customized, users need to be familiar with the codes for each spare part or machine. This suggests it could be useful to include search or autocomplete functionalities in the code fields to facilitate registration without the need to memorize codes.
- The test results demonstrate that the maintenance module has a solid and intuitive foundation; however, the high level of customization within the ERP creates a critical dependency on knowing or memorizing specific machine and spare part codes, which increases cognitive load and was reflected in the perceived need for prior training. In this scenario, the integration of an optimally trained AI Assistance Chatbot emerges as the definitive tool to achieve perfect usability: by allowing technicians and operators to query codes, log incidents, or associate spare parts using natural language in real time, the assistant will completely eliminate interface friction, guarantee an error-free workflow, and transform the system into a 100% seamless, autonomous, and instantly adoptable solution on the plant floor.