# [ABAP Docu Number] – [Document Title]

Created by [Author], last updated on [YYYY‑MM‑DD] · [optional: X minute read]

## Header

| Field                         | Value                           |
|------------------------------|---------------------------------|
| ABAP Docu Number             | [e.g., DNMDG####]               |
| SAP Package                  | [e.g., YO_MD_…]                 |
| Technical Owner (Consultant) | [Full Name or @handle]          |
| RB Responsible               | [Full Name]                     |
| [optional: Application Area] | [e.g., MDG-M / VDS / VERP]      |
| [optional: System/Module]    | [e.g., ECC / S4 / MDGM]         |

## Change Log

| Date        | Author                 | Dev. Number   | Description / Reason for Change                                                                 | References                 |
|-------------|------------------------|---------------|---------------------------------------------------------------------------------------------------|----------------------------|
| [YYYY-MM-DD]| [Name or @handle]      | [RBMDG####]   | [Short description of change]                                                                    | [Jira/INC/REQTASK IDs]     |
| …           | …                      | …             | …                                                                                                 | …                          |

## Table of Contents

- [Introduction / Overview](#introduction--overview)
- [Functional Context](#functional-context)
- [HLA – High Level Architecture](#hla--high-level-architecture)
- [Technical Interfaces](#technical-interfaces)
- [User Interfaces](#user-interfaces)
- [Authorizations](#authorizations)
- [Technical Objects](#technical-objects)
  - [Object Summary](#object-summary)
  - [Object Details](#object-details)
- [Additional Information](#additional-information)

---

## Introduction / Overview

<!-- Briefly explain the purpose and scope of this document, the problem being solved, and the key outcomes. -->
[Provide a concise overview: what the development is, and why it exists. Mention if it’s project-specific or reusable.]

## Functional Context

<!-- Describe how the object fits into the business/application process, key triggers, dependencies on frameworks/config, and runtime conditions. -->
[Explain relevant process context, where/when it runs, MDG framework hooks (e.g., derivation/validation), and any preconditions.]

## HLA – High Level Architecture

<!-- Summarize the architecture. Include inheritance relationships, key components/classes, and how they interact. Diagrams can be added as images if desired. -->
[Outline key classes/components, inheritance tree, and main data flows.]

## Technical Interfaces

<!-- List any interfaces (classes, function modules, services) exposed or consumed. Document method signatures if important. -->
- [Interface/Class/Service Name]: [Purpose, usage, key methods or endpoints]
- [Optional: parameters, return values, and error handling]

## User Interfaces

<!-- Specify UI components, FPM GUIBBs, OVP/OIF app configurations, and how the feeder/field-control classes are used. -->
| Config ID                      | Description                                      | Web Dynpro Component   |
|--------------------------------|--------------------------------------------------|------------------------|
| [YO_…]                         | [UIBB description]                               | [FPM_FORM_UIBB_GL2…]   |

[Add additional UI components or configurations as needed.]

## Authorizations

<!-- List relevant roles/ACE rights and any UI field control gated by authorization. -->
- Roles: [e.g., PFCG roles]
- ACE Rights: [If applicable]
- [Optional: conditions affecting field visibility/editability]

## Technical Objects

### Object Summary

<!-- Provide a quick overview table of all technical objects covered by the document. -->
| Object Name                          | Object Type             | Description                                                    |
|--------------------------------------|-------------------------|----------------------------------------------------------------|
| [YOCL_…]                             | Class (ABAP Objects)    | [Short description]                                            |
| [YOCL_…]                             | Class (ABAP Objects)    | [Short description]                                            |
| …                                    | …                       | …                                                              |

### Object Details

<!-- Create a subsection per object. Duplicate this block for each object. -->

#### [Object Name] ([Object Type])

[High-level description of the object’s responsibility and where/how it is invoked.]

- Sub Objects (Methods)
  | Sub Object / Method                           | Description                                                                 |
  |-----------------------------------------------|-----------------------------------------------------------------------------|
  | [CLASS_CONSTRUCTOR]                           | [Purpose, e.g., mandatory calls or initialization]                          |
  | [IF_…~GET_DATA (redefinition)]                | [Triggering actions, UI updates, etc.]                                      |
  | [GET_KEY_PREFIX / utility methods]            | [Key assignment logic, defaults]                                            |
  | …                                             | …                                                                           |

- Attributes/Parameters
  | Parameter ID / Name | Description                                 |
  |---------------------|---------------------------------------------|
  | [PLANT]             | [Plant number]                              |
  | [SOURCE]            | [Source field/value used by rule]           |
  | [USER_AGENT]        | [Agent executing last WF step / context]    |
  | …                   | …                                           |

- Business Logic

  <!-- Describe the processing logic clearly with bullet points.-->

- Customizing / Tables Referenced
  - [YYMDG_CONFIG_TAB] – [Configuration of...]
  - [T001W] – [Plants]
  - [Other relevant tables]

- Error Handling and Validation
  - [Describe validation checks, failure modes, and how errors are surfaced/logged.]

---

## Additional Information

<!-- Optional: notes, limitations, future enhancements, related documents, or cross-links. -->
- Limitations: [List constraints]
- Future Enhancements: [Planned changes]
- Related Documents: [Link to other docs]
- Notes: [Any supporting information]

---

<!-- Authoring Notes (do not delete):
- Keep headings consistent to enable anchor links in the Table of Contents.
- Use the “Object Details” block per class/object to maintain clarity and reuse.
- Tables help mirror configuration and dependency matrices clearly.
- For GitHub Wiki, prefer Markdown tables and lists over images unless necessary.
- If an object does not use some sections (e.g., Technical Interfaces), leave the section with a brief “Not applicable” or remove it if agreed by the team.
-->