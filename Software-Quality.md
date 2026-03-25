The project follows a clear and consistent naming convention to ensure readability, maintainability, and scalability of the codebase. 

# Naming Standars

The conventions used are based on official style guides and widely accepted community practices for TypeScript/JavaScript (Angular).

Adopting these standards allows all team members to maintain consistency across the code, facilitates collaboration, and reduces the likelihood of misunderstandings or errors.

## General Naming Principles
* Use descriptive and meaningful names
* Avoid abbreviations unless they are well known
* Maintain consistency across the entire project
* Use English for all identifiers

## Frontend (Angular - TypeScript)
* Components → PascalCase
> Example: MaintenanceDashboardComponent
* Files (components, services, etc.) → kebab-case
> Example: maintenance-dashboard.component.ts
* Variables and functions → camelCase
> Example: getMachineData(), spareList
* Constants → UPPER_SNAKE_CASE
> Example: MAX_RETRIES
* Services → PascalCase + Service suffix
> Example: MachineService
* Interfaces / Models → PascalCase
> Example: Machine, SparePart


## Database Naming (SQL Server)
* Tables → tbl + man (current module) + table name (if it is one word -> 6 letters. If there are 2 words, 3 letters for each)
> Example: tblmanMaquin, tblmanPartMaqu
* Columns → same as tables
> Example: idMaqu, name, CodiMaqu
* Primary same as columns
* Foreign keys → <entity>_id
> Example: machine_id


# Static Code Analysis
The project uses Sonarqube as the primary static code analysis tool to ensure code quality, maintainability, and adherence to best practices.

SonarQube was deployed using Docker, and the analysis is executed through a separate container running SonarScanner CLI. This setup guarantees an isolated and consistent environment across different development machines.