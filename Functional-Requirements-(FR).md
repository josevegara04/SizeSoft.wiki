### FR01 – Spare Parts Catalog
The system must manage the spare parts inventory and its relationship to equipment/assets, allowing the registration of stock levels, storage locations, costs, and minimum stock thresholds to enable control and replenishment.

### FR02 – Failure and Activity Classification
The system must allow parameterization of: (a) maintenance/failure causes, (b) maintenance types (preventive, corrective, predictive), and (c) standard service activities (including description and, where applicable, estimated duration/suggested resources).

### FR03 – Operator and Profile Management
The system must allow the management of operators and profiles, including roles/permissions and knowledge/competency profiles, in accordance with the company’s requirements.

### FR04 – Failure and Activity Classification
The system must allow parameterization of: (a) maintenance/failure causes, (b) maintenance types (preventive, corrective, predictive), and (c) standard service activities (including description and, where applicable, estimated duration/suggested resources).

### FR05 – Maintenance Scheduling
The system must allow the creation and management of a preventive maintenance schedule per equipment, based on time frequency (days/weeks/months) or usage (e.g., engine hours), ensuring the schedule is traceable and available for consultation.

### FR06 – Work Order Management (WO)
The system must allow the creation, assignment, execution, and closure of work orders, linking at minimum: the equipment/asset, maintenance type, responsible technician, performed activities, used spare parts, and associated downtime.

### FR07 – Plant Logbook (manual entry)
The system must allow the plant operator to manually enter and save events, incidents, and updates occurring during production shifts, storing them in a chronological logbook and associating at minimum: date/time, shift, operator, line/area or equipment, incident type, and description.

### FR08 – Resource Consumption (spare parts, labor hours, and export)
Upon closing a work order, the system must record spare parts consumption and labor hours invested, update inventory according to the recorded consumption, and allow exporting the required report to Excel.

### FR09 – Availability Report
The system must calculate uptime and downtime for each piece of equipment or production line.

### FR10 – Management Indicators (Operational and Cost KPIs)
The system must generate automatic indicators and reports at minimum for:

Compliance with scheduled maintenance (on time).

Compliance with planned duration (planned vs. actual time).

Downtime (by equipment/line).

Maintenance cost vs. budget (if budget is managed).
Additionally, where applicable, MTBF and MTTR.

### FR11 – Maintenance History
The system must allow querying the full intervention history for a specific asset, including work orders, dates, activities, spare parts, downtime, responsible parties, and costs, for auditing and recurring-failure analysis.

### FR12 – Alerts (Email)
The system must generate and send email alerts for: upcoming maintenance, excessive downtime, and excessive costs.

### FR13 – Reports
The system must allow generating reports for: equipment asset records (asset “life sheet”), maintenance history, inventories, scheduled vs. completed maintenance, spare parts consumption, and plant incidents.