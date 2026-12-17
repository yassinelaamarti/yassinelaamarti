<div align="center">
<img src="https://readme-typing-svg.herokuapp.com?font=Montserrat&weight=800&size=40&duration=2500&pause=1000&color=714B67&center=true&vCenter=true&repeat=false&width=700&height=70&lines=YASSINE+LAAMARTI" alt="Yassine Laamarti" /><br/>
<sub><b>ODOO DEVELOPER &nbsp;·&nbsp; ERP FUNCTIONAL ANALYST &nbsp;·&nbsp; ODOO × SAP</b><br/><br/></sub>
<p><img src="https://img.shields.io/badge/Odoo-17_%26_18_%C2%B7_Modules_%C2%B7_REST_API-714B67?style=flat-square&logo=odoo&logoColor=white" /> <img src="https://img.shields.io/badge/SAP-ABAP_Cloud_%C2%B7_RAP_%C2%B7_Fiori-0070F2?style=flat-square&logo=sap&logoColor=white" /> <a href="#contact"><img src="https://img.shields.io/badge/PFE-From_January_2027-2E7D32?style=flat-square" /></a></p>
<p><a href="#about">About</a> &nbsp;·&nbsp; <a href="#projects">Projects</a> &nbsp;·&nbsp; <a href="#skills">Skills</a> &nbsp;·&nbsp; <a href="#experience">Experience</a> &nbsp;·&nbsp; <a href="#certifications">Certifications</a> &nbsp;·&nbsp; <a href="#education">Education</a> &nbsp;·&nbsp; <a href="#contact">Contact</a></p>
</div>

---

<a name="about"></a>
## About

5th-year Engineering student specializing in **Information Systems Management & Governance** (ENSIASD). I design, build and integrate **ERP solutions**, with **Odoo** as my core stack (Odoo 17 & 18: custom modules, business workflows, REST APIs, integrations) and **SAP** (ABAP Cloud, RAP, CDS, Fiori) as a complementary skill set, across the full project lifecycle: requirements gathering, functional analysis, technical design, development and testing.

<div align="center">

<img src="https://img.shields.io/badge/Odoo_Projects-4-714B67?style=flat-square&labelColor=0D1117" /> <img src="https://img.shields.io/badge/Internships-4-2E7D32?style=flat-square&labelColor=0D1117" /> <img src="https://img.shields.io/badge/JWT_REST_APIs-14-009688?style=flat-square&labelColor=0D1117" /> <img src="https://img.shields.io/badge/SAP_Certifications-2_x_100%25-0070F2?style=flat-square&labelColor=0D1117" />

</div>

<br/>

<table>
<tr>
<td width="50%" valign="top">

<img src="https://img.shields.io/badge/Odoo-714B67?style=flat-square&logo=odoo&logoColor=white" />

- **Odoo Developer & Functional Analyst** internship (3 months)
- **Odoo 18 Community** maintenance & after-sales suite (5 modular addons)
- **6 custom HR modules** and a 9-module academic ERP
- **JWT-secured REST APIs** and XML-RPC integrations
- Odoo-backed **React Native** app and **AI analytics** platform

</td>
<td width="50%" valign="top">

<img src="https://img.shields.io/badge/SAP-0070F2?style=flat-square&logo=sap&logoColor=white" />

- **2 SAP certifications**, both at **100%**
- End-to-end **RAP application** (managed, draft, actions, 3 OData V4 services)
- **Fiori Elements** UIs and CDS-based dashboards
- **Clean Core** and ABAP Cloud best practices

</td>
</tr>
</table>

| | |
|:--|:--|
| **Seeking** | Final-year internship (PFE) starting **January 2027** |
| **Target roles** | Odoo ERP development & integration · Functional / Business Analysis · ERP Consulting (Odoo, SAP) |

---

<a name="projects"></a>
## Projects

### Uptime Service

<img src="https://img.shields.io/badge/Platform-Odoo_18_Community-714B67?style=flat-square&logo=odoo&logoColor=white" /> <img src="https://img.shields.io/badge/Status-v1.0.0--beta-F9A825?style=flat-square" /> <img src="https://img.shields.io/badge/Type-Personal_project-6E7681?style=flat-square" /> <a href="https://github.com/yassinelaamarti/uptime-service"><img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white" /></a>

> Maintenance and after-sales (SAV) management platform for **HVAC and industrial equipment** on **Odoo 18 Community**, with no dependency on Odoo Enterprise. From client equipment inventory to quotes and contractual preventive maintenance, every business transition is controlled server-side. Built as **5 lightweight modular addons**, shipped with Docker Compose and PostgreSQL 16.

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/yassinelaamarti/uptime-service/main/docs/img/04-fiche-ticket-sla.png" alt="Ticket with SLA deadlines" /></td>
<td width="50%"><img src="https://raw.githubusercontent.com/yassinelaamarti/uptime-service/main/docs/img/06-intervention-bon-pdf.png" alt="Intervention with parts and PDF report" /></td>
</tr>
<tr>
<td align="center"><sub><i>Ticket: stages, warranty coverage and dual SLA deadlines</i></sub></td>
<td align="center"><sub><i>Intervention with spare parts and PDF work order</i></sub></td>
</tr>
</table>

| Area | What it delivers |
|:--|:--|
| **Equipment & warranty** (`upt_core`) | Client equipment records, warranty status, client/site consistency, dedicated security groups |
| **Helpdesk & SLA** (`upt_helpdesk`) | SAV tickets with 8 controlled stages, **dual SLA** computed on working calendars, 15-min cron |
| **Field service** (`upt_field_service`) | Interventions, technician calendar, manager validation, **QWeb PDF** work order |
| **Stock & quotes** (`upt_stock`) | Spare-parts consumption with free-quantity control, idempotent stock transfers, returns, **quotes with 20% VAT** |
| **Preventive contracts** (`upt_contract`) | Maintenance contracts, quotas, preventive plans and **anti-duplicate** scheduled visits |
| **Quality & delivery** | Automated test suite, idempotent CSV import, PostgreSQL backup scripts, documented architecture decisions (ADR) |

![Odoo 18](https://img.shields.io/badge/Odoo_18-714B67?style=flat-square&logo=odoo&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![QWeb](https://img.shields.io/badge/QWeb_Reports-714B67?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-316192?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![XML-RPC](https://img.shields.io/badge/XML--RPC-2D5F7E?style=flat-square)

<br/>

### SmartERP AI

<img src="https://img.shields.io/badge/Platform-Odoo_17-714B67?style=flat-square&logo=odoo&logoColor=white" /> <img src="https://img.shields.io/badge/Status-Delivered-2E7D32?style=flat-square" /> <img src="https://img.shields.io/badge/Team-3_members-6E7681?style=flat-square" /> <a href="https://github.com/yassinelaamarti/smarterp-ai"><img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white" /></a>

> SaaS analytics platform with a **conversational AI agent** built on top of **Odoo 17**. It reads Odoo data (sales, CRM, stock, collections) through **XML-RPC**, syncs it to a PostgreSQL cache, and turns it into KPIs, alerts and actionable recommendations. Developed during my internship at UrikaCloud.

| Area | What it delivers |
|:--|:--|
| **Odoo integration** | **Read-only XML-RPC** connector on `sale.order`, `crm.lead`, stock and collections, periodic sync (15 min) to a PostgreSQL cache |
| **KPI dashboard** | Revenue, average basket, gross margin, CRM pipeline, stock, unpaid invoices over 60 days |
| **Alerts & recommendations** | Threshold-based alerts, business health score, recommendation lifecycle (Pending / Acknowledged / Executed / Dismissed) |
| **AI layer** | Conversational agent and executive summary reports (Groq LLM) |
| **Reporting** | Automated daily, weekly and monthly email reports |

![Odoo](https://img.shields.io/badge/Odoo_17-714B67?style=flat-square&logo=odoo&logoColor=white)
![XML-RPC](https://img.shields.io/badge/XML--RPC-2D5F7E?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

<br/>

### Smart HR AI

<img src="https://img.shields.io/badge/Platform-Odoo_17-714B67?style=flat-square&logo=odoo&logoColor=white" /> <img src="https://img.shields.io/badge/Status-Delivered-2E7D32?style=flat-square" /> <img src="https://img.shields.io/badge/Team-3_members-6E7681?style=flat-square" /> <a href="https://github.com/yassinelaamarti/Rh_automatise-odoo"><img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white" /></a>

> HR automation suite on **Odoo 17**: **6 custom modules** (recruitment, skills, leave, attendance, appraisals, AI API) exposed through a **JWT-secured REST API** with scoped roles, and a companion **React Native / Expo** mobile app connected live to Odoo.

| Area | What it delivers |
|:--|:--|
| **Custom Odoo modules** | Recruitment, skills, leave, attendance and evaluations, with AI-enriched back-office views |
| **Secured API** | JWT authentication, role-based scopes, OpenAPI contract shared between backend and mobile |
| **Mobile app** | Clock-in, leave requests and calendar, document requests, performance score |
| **AI features** | AI-generated weekly HR summary (Gemini) |

![Odoo](https://img.shields.io/badge/Odoo_17-714B67?style=flat-square&logo=odoo&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JWT](https://img.shields.io/badge/JWT_REST_API-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native_+_Expo-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

<br/>

### Sales & Inventory Management

<img src="https://img.shields.io/badge/Platform-SAP_ABAP_Cloud-0070F2?style=flat-square&logo=sap&logoColor=white" /> <img src="https://img.shields.io/badge/Status-Completed-2E7D32?style=flat-square" /> <img src="https://img.shields.io/badge/Type-Personal_project-6E7681?style=flat-square" /> <a href="https://github.com/yassinelaamarti/sap-abap-rap-sales-inventory-management"><img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white" /></a>

> End-to-end sales order and stock management application built with the **ABAP RESTful Application Programming Model (RAP)** on **ABAP Cloud**, with **SAP Fiori Elements** UIs. Users create multi-line orders, follow them from confirmation to shipment, receive stock per plant, and spot at a glance which products are at risk of running out. Developed with ABAP Development Tools on an ABAP Cloud practice system, following **Clean Core** principles.

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/yassinelaamarti/sap-abap-rap-sales-inventory-management/main/screenshots/12-order-object-page.png" alt="Order object page" /></td>
<td width="50%"><img src="https://raw.githubusercontent.com/yassinelaamarti/sap-abap-rap-sales-inventory-management/main/screenshots/29-dashboard-stock-risk.png" alt="Stock risk dashboard" /></td>
</tr>
<tr>
<td align="center"><sub><i>Sales order with line amounts and total</i></sub></td>
<td align="center"><sub><i>Dashboard: stock risk by product and plant</i></sub></td>
</tr>
</table>

| Area | What it delivers |
|:--|:--|
| **Sales orders** | Multi-line orders with **draft** support, automatic numbering, amounts recalculated on every change |
| **Lifecycle** | `New → Confirmed → Shipped` (or `Cancelled`) with state-driven actions; shipping decreases physical stock |
| **Stock control** | **Blocking availability check** per product and plant; value help limited to products in stock |
| **Inventory** | Stock per plant, **Receive Stock** action, full **movement history** |
| **Dashboard** | *Orders by Status* and *Stock Risk* (`OK` / `At risk` / `Out of stock`) computed in SQL through CDS |
| **Integrity** | ETag concurrency control, validations, determinations, 14 documented business rules |

![ABAP Cloud](https://img.shields.io/badge/ABAP_Cloud-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![RAP](https://img.shields.io/badge/RAP_Managed_+_Draft-2D5F7E?style=flat-square)
![CDS](https://img.shields.io/badge/CDS_View_Entities-2D5F7E?style=flat-square)
![OData V4](https://img.shields.io/badge/OData_V4-2D5F7E?style=flat-square)
![Fiori](https://img.shields.io/badge/SAP_Fiori_Elements-0070F2?style=flat-square&logo=sap&logoColor=white)
![Clean Core](https://img.shields.io/badge/Clean_Core-2E7D32?style=flat-square)
![abapGit](https://img.shields.io/badge/abapGit-2D5F7E?style=flat-square)

<br/>

### Other projects

| Project | Stack | Highlights |
|:--|:--|:--|
| **Academic ERP** (Odoo) | Odoo 17 · Python · PostgreSQL · Django | 9 business modules, 14 JWT-secured REST APIs, student portal, functional testing |
| **Darija Tourist** | React Native · Node.js · Gemini 2.5 Flash · Whisper | Language-learning and tourism app, CI/CD with GitHub Actions |

---

<a name="skills"></a>
## Skills

| Domain | Technologies |
|:--|:--|
| **Odoo** | ![Odoo](https://img.shields.io/badge/Odoo_17_%26_18-714B67?style=flat-square&logo=odoo&logoColor=white) ![Modules](https://img.shields.io/badge/Custom_Modules-714B67?style=flat-square) ![Workflows](https://img.shields.io/badge/Business_Workflows-714B67?style=flat-square) ![QWeb](https://img.shields.io/badge/QWeb_Reports-714B67?style=flat-square) ![XML-RPC](https://img.shields.io/badge/XML--RPC-2D5F7E?style=flat-square) ![REST](https://img.shields.io/badge/API_REST_+_JWT-009688?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) |
| **Analysis & Design** | ![Requirements](https://img.shields.io/badge/Requirements_Gathering-2D5F7E?style=flat-square) ![Functional](https://img.shields.io/badge/Functional_Analysis-2D5F7E?style=flat-square) ![Solution](https://img.shields.io/badge/Solution_Design_ERP-2D5F7E?style=flat-square) ![UML](https://img.shields.io/badge/UML-2D5F7E?style=flat-square) ![Merise](https://img.shields.io/badge/Merise-2D5F7E?style=flat-square) |
| **Backend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) |
| **Frontend & Mobile** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) |
| **Databases & DevOps** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |
| **Data & BI** | ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit_learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) |
| **SAP / ABAP** | ![ABAP Cloud](https://img.shields.io/badge/ABAP_Cloud-0FAAFF?style=flat-square&logo=sap&logoColor=white) ![RAP](https://img.shields.io/badge/RAP-2D5F7E?style=flat-square) ![CDS](https://img.shields.io/badge/CDS_Views-2D5F7E?style=flat-square) ![Fiori](https://img.shields.io/badge/SAP_Fiori-0070F2?style=flat-square&logo=sap&logoColor=white) ![CAP](https://img.shields.io/badge/SAP_CAP-2D5F7E?style=flat-square) ![BTP](https://img.shields.io/badge/SAP_BTP-0070F2?style=flat-square&logo=sap&logoColor=white) ![DDIC](https://img.shields.io/badge/Data_Dictionary-2D5F7E?style=flat-square) |

---

<a name="experience"></a>
## Experience

### Odoo Developer & Functional Analyst Intern
**UrikaCloud** · Meknès &nbsp;|&nbsp; `Jun – Aug 2026`

- Configured **Odoo 17** (Sales, CRM, Inventory, Collections) and turned business requirements into functional specifications.
- **SmartERP**: read-only Odoo integration via XML-RPC synced to PostgreSQL, with a diagnostic and recommendation engine (business health score, threshold-based alerts).
- **Smart HR**: 6 custom Odoo modules (recruitment, skills, leave, attendance, evaluations) exposed through a JWT-secured REST API, with a companion React Native/Expo mobile app.

<sub>**Stack:** Odoo 17 · Python · XML-RPC · PostgreSQL · REST · JWT · FastAPI · React Native / Expo</sub>

<br/>

### Functional Analyst & IS Developer Intern
**Sidi Saïd Hospital** · Meknès &nbsp;|&nbsp; `Jul – Aug 2025`

- Designed and independently developed, end-to-end, a hospital information system: secure patient records, appointments, medication stock, unpaid invoices.
- Built a 3-tier architecture with secured APIs and real-time voice interaction (Web Speech API).

<sub>**Stack:** Next.js · React · Spring Boot · MySQL · Spring Security · JWT · BCrypt</sub>

<br/>

### Functional Analyst & Mobile Developer Intern
**CMMS, SysPartenaire** · Casablanca &nbsp;|&nbsp; `2024`

- Modeled business processes (UML, Merise) and developed a mobile CMMS app for equipment, incident, intervention and spare-parts management.

<sub>**Stack:** Flutter · UML · Merise</sub>

---

<a name="certifications"></a>
## Certifications

Complementary SAP credentials, alongside my hands-on Odoo work.

| Certification | Code | Score | Date | Proof |
|:--|:--:|:--:|:--:|:--:|
| **SAP Certified Associate – Back-End Developer – ABAP Cloud** | `C_ABAPD_2601` | **100%** | Sept 29, 2026 | [Credly ↗](https://www.credly.com/badges/3d9c9ee2-6182-44a4-9510-be5fd2166ccc) |
| **SAP Certified – Backend Developer – SAP Cloud Application Programming Model** | `C_CPE_2601` | **100%** | Sept 14, 2026 | [Credly ↗](https://www.credly.com/badges/41c565ab-b30d-4950-b7c6-c60353bb6a5d) |

---

<a name="education"></a>
## Education

| Period | Institution | Program | Distinction |
|:--|:--|:--|:--|
| **2027** (expected) | **ENSIASD** | Engineering Cycle (5th year), Information Systems Management & Governance (MGSI) | |
| | **EST Meknès** | University Diploma of Technology (DUT), Computer Science | Honors |
| | **Lycée Kasbat, Meknès** | Baccalaureate in Physical Sciences | Honors |

---

<a name="contact"></a>
## Contact

> Seeking a **PFE internship starting January 2027**: Odoo ERP development & integration, Functional Analysis (SAP ABAP Cloud as a complementary skill).

<div align="center">

<a href="mailto:yassinelaamarti362@gmail.com"><img src="https://img.shields.io/badge/Email-yassinelaamarti362%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a> <a href="https://www.linkedin.com/in/yassine-laamarti/"><img src="https://img.shields.io/badge/LinkedIn-yassine--laamarti-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a> <a href="https://github.com/yassinelaamarti"><img src="https://img.shields.io/badge/GitHub-yassinelaamarti-181717?style=flat-square&logo=github&logoColor=white" /></a>

</div>
</document_content>
