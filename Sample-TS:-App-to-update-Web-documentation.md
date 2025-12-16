# TS_AI_HM_1001 – ABAP Source Extract & Compare (FPM GUIBB)

Created by Szymon Nowacki, last updated on 2025-12-16

## Header

| Field                         | Value                           |
|------------------------------|---------------------------------|
| ABAP Docu Number             | TS_AI_HM_1001                   |
| SAP Package                  | ZHM_UI_WEB_DOC_UPDT             |
| Technical Owner (Consultant) | Szymon Nowacki                  |
| RB Responsible               | [TBD]                           |
| [optional: Application Area] | Knowledge Management            |
| [optional: System/Module]    | [TBD]                           |

## Change Log

| Date        | Author           | Dev. Number   | Description / Reason for Change                                 | References |
|-------------|------------------|---------------|------------------------------------------------------------------|------------|
| 2025-12-16  | Szymon Nowacki   | [TBD]         | Initial documentation based on current implementation            | [TBD]      |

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

This development provides a Floorplan Manager (FPM) FORM UIBB–based utility to extract ABAP sources and related artifacts by object, package, or transport request, serialize the results to JSON, and render a navigable HTML tree. It lays the groundwork for source comparison and documentation generation.

Key outcomes:
- Identify the user-entered key (object/package/transport) and resolve to a set of source “files”
- Produce JSON (for downstream processing) and HTML (for immediate viewing)
- Provide a placeholder HTML for compare output; future actions will support documentation generation

## Functional Context

- Invoked from an FPM application (Application ZHM_DOC_BY_TRANSPORT) hosting a FORM UIBB (ZHM_WBDU_TOP_FORM).
- User enters a request identifier and triggers the “Extract content” action.
- The helper class determines the object type using TADIR and delegates extraction to a controller class (zhm_cl_mlt_upl_cntrl).
- The results are surfaced back in the form:
  - trans_content: JSON structure of extracted items (read-only)
  - trans_content_html: HTML tree rendering of the extracted items
  - comparison_html: “retro standby” placeholder to be replaced by future comparison output

## HLA – High Level Architecture

- ZCL_HM_WBDU_FORM_FDR (FPM Feeder)
  - Implements IF_FPM_GUIBB and IF_FPM_GUIBB_FORM
  - Builds field catalog dynamically from ZCL_HM_WBDU_HELPER=>GS_TOP_FORM_FIELDS
  - Defines actions: EXTRACT_SOURCE, LOAD_HTML, GEN_DOC
  - Handles events and synchronizes form data to/from the helper class

- ZCL_HM_WBDU_HELPER (Helper/Service)
  - Holds shared state: GS_TOP_FORM_FIELDS (form data) and GS_EXTRACTED_SOURCES
  - Resolves object type from TADIR; orchestrates extraction via zhm_cl_mlt_upl_cntrl
  - Produces trans_content (JSON via /ui2/cl_json) and trans_content_html (custom HTML)
  - Provides GET_WEB_PAGE_CONTENT for basic HTTP GET
  - Provides GET_SAMPLE_HTML_TST for a placeholder comparison HTML

- External dependency (not part of provided code)
  - zhm_cl_mlt_upl_cntrl controller:
    - gs_process_data-obj_name: set by helper
    - gt_list_files: list of extracted “files” with fields file and data
    - extraction methods: extract_from_table_values, extract_from_program, extract_from_class, extract_from_package, extract_from_request

## Technical Interfaces

- IF_FPM_GUIBB_FORM (ZCL_HM_WBDU_FORM_FDR)
  - GET_DEFINITION
    - Builds field catalog from helper structure
    - Sets TRANS_CONTENT read-only, TRANS_REQ mandatory
    - Declares actions: EXTRACT_SOURCE, LOAD_HTML, GEN_DOC
  - GET_DATA
    - On EXTRACT_SOURCE: returns current helper data and marks as changed
    - Always sets comparison_html to helper’s placeholder
    - Initializes TRANS_CONTENT with a default message if empty
  - PROCESS_EVENT
    - EXTRACT_SOURCE: invokes helper EXTRACT_SOURCE
    - LOAD_HTML: reserved (message examples commented out)
    - GEN_DOC: reserved (no implementation)
  - FLUSH
    - Copies form data into helper GS_TOP_FORM_FIELDS

- ZCL_HM_WBDU_HELPER methods
  - EXTRACT_OBJECTS()
    - Input: gs_top_form_fields-trans_req (uppercased)
    - Looks up TADIR->OBJECT by OBJ_NAME; delegates to controller:
      - TABL → extract_from_table_values
      - PROG → extract_from_program
      - CLAS / INTF → extract_from_class
      - DEVC → extract_from_package
      - OTHERS → extract_from_request (transport fallback)
  - EXTRACT_SOURCE()
    - Calls EXTRACT_OBJECTS()
    - Transforms zhm_cl_mlt_upl_cntrl=>gt_list_files into tt_sources:
      - object = 'source'
      - type = 'SAP code and development: {file}'
      - full_text = data
    - Wraps into gs_extracted_sources (object='info_sources', sources=lt_sources)
    - Serializes JSON into gs_top_form_fields-trans_content
    - Renders HTML via GET_SOURCES_AS_HTML_TREE into gs_top_form_fields-trans_content_html
  - GET_SOURCES_AS_HTML_TREE(iv_root_name, it_content) -> rv_html
    - Produces a styled HTML tree with collapsible “Full text” blocks
  - GET_SAMPLE_HTML_TST() -> rv_html
    - Returns a “TEXT COMPARE — STANDBY” retro HTML
  - GET_WEB_PAGE_CONTENT(iv_url) -> rv_content
    - HTTP GET with headers: Accept, Accept-Encoding=identity, User-Agent
    - Returns body on 200; otherwise “HTTP error <code> <reason>”
    - Catches cx_root and returns exception text; closes client

- External APIs/Tables
  - /ui2/cl_json (serialize)
  - cl_http_client, if_http_client, if_http_request
  - TADIR

## User Interfaces

| Config ID / Component                    | Description                                   | Web Dynpro Component   |
|------------------------------------------|-----------------------------------------------|------------------------|
| Application ZHM_DOC_BY_TRANSPORT         | Host application for the extraction UI        | [OVP/OIF hosting FPM]  |
| Form UIBB: ZHM_WBDU_TOP_FORM             | FORM UIBB with feeder ZCL_HM_WBDU_FORM_FDR    | FPM_FORM_UIBB_GL2      |

Fields (from GS_TOP_FORM_FIELDS):
- trans_req: mandatory input
- trans_content: read-only JSON output
- trans_content_html: HTML rendering of extracted content
- source_html, source_as_txt, output_as_txt: reserved for future use
- comparison_html: placeholder compare HTML injected by helper

Actions:
- EXTRACT_SOURCE: Extract content
- LOAD_HTML: Reserved (no current logic)
- GEN_DOC: Reserved (future documentation generation)

## Authorizations

- No explicit checks in code. Access usually governed by:
  - FPM application roles (PFCG) and repository object read permissions
  - HTTP calls subject to ICM/proxy/network policy if used
- Please confirm specific roles and any ACE-based field control if applicable.

## Technical Objects

### Object Summary

| Object Name          | Object Type          | Description                                                     |
|----------------------|----------------------|-----------------------------------------------------------------|
| ZCL_HM_WBDU_HELPER   | Class (ABAP Objects) | Extraction orchestration; JSON/HTML rendering; HTTP utility     |
| ZCL_HM_WBDU_FORM_FDR | Class (ABAP Objects) | FPM FORM UIBB feeder: field catalog, actions, events            |

### Object Details

#### ZCL_HM_WBDU_HELPER (Class)

High-level responsibility:
- Central service for extraction orchestration and UI output generation.

- Sub Objects (Methods)
  | Sub Object / Method      | Description                                                                 |
  |--------------------------|-----------------------------------------------------------------------------|
  | EXTRACT_OBJECTS          | Resolve TADIR type; delegate extraction to zhm_cl_mlt_upl_cntrl             |
  | EXTRACT_SOURCE           | Build tt_sources; serialize to JSON; render HTML tree                       |
  | GET_SOURCES_AS_HTML_TREE | Generate styled HTML tree of extracted items                                |
  | GET_SAMPLE_HTML_TST      | Provide standby comparison HTML                                             |
  | GET_WEB_PAGE_CONTENT     | Perform HTTP GET with basic headers and safe cleanup                        |

- Attributes/Parameters
  | Name                         | Description                                                           |
  |------------------------------|-----------------------------------------------------------------------|
  | GS_TOP_FORM_FIELDS           | t_top_form_fields: in/out data for UI                                 |
  | GS_EXTRACTED_SOURCES         | t_sources_colection: wrapped sources for serialization                 |
  | t_top_form_fields.trans_req  | Request key (object/package/transport)                                |
  | t_top_form_fields.trans_content      | JSON string with extracted sources                       |
  | t_top_form_fields.trans_content_html | HTML tree of extracted sources                           |
  | t_top_form_fields.source_html        | Reserved                                                      |
  | t_top_form_fields.source_as_txt      | Reserved                                                      |
  | t_top_form_fields.output_as_txt      | Reserved                                                      |
  | t_top_form_fields.comparison_html    | Placeholder compare HTML                                     |

- Business Logic
  - Normalize trans_req to upper case; store into controller process data
  - TADIR lookup to determine object type and call matching extraction
  - Map controller gt_list_files to internal tt_sources
  - JSON serialization using camelCase option, ISO timestamps, and numc as string
  - HTML tree rendering per item with expandable full text

- Customizing / Tables Referenced
  - TADIR

- Error Handling and Validation
  - HTTP utility returns error strings and safely closes client
  - Extraction: no explicit UI error messages; placeholders exist (commented) in feeder

#### ZCL_HM_WBDU_FORM_FDR (Class)

High-level responsibility:
- Bridge between FPM UI and helper; manage field metadata and event lifecycle.

- Sub Objects (Methods)
  | Sub Object / Method                 | Description                                                                 |
  |-------------------------------------|-----------------------------------------------------------------------------|
  | IF_FPM_GUIBB_FORM~GET_DEFINITION    | Dynamic field catalog; action definition; field attributes                  |
  | IF_FPM_GUIBB_FORM~GET_DATA          | Populate comparison_html; default text for trans_content; handle EXTRACT_SOURCE UI update |
  | IF_FPM_GUIBB_FORM~PROCESS_EVENT     | Invoke helper extraction; reserved hooks for future actions                 |
  | IF_FPM_GUIBB_FORM~FLUSH             | Persist UI input to helper’s GS_TOP_FORM_FIELDS                             |

- Customizing / Tables Referenced
  - None

- Error Handling and Validation
  - Minimal; relies on helper; messaging examples provided but commented out

---

## Additional Information

- Limitations:
  - Depends on zhm_cl_mlt_upl_cntrl (not provided) for actual extraction logic
  - Only a subset of TADIR object types explicitly routed; others fall back to transport extraction
  - No real compare/diff yet; comparison_html is a placeholder
  - HTTP utility does not handle compressed responses

- Future Enhancements:
  - Implement GEN_DOC workflow and populate source_html/source_as_txt/output_as_txt
  - Add comparison engine and visualization
  - Improve error handling and user feedback
  - Extend supported object types and metadata

- Related Documents:
  - [TBD: FPM application setup for ZHM_DOC_BY_TRANSPORT]
  - [TBD: Controller class (zhm_cl_mlt_upl_cntrl) specification]

- Notes:
  - JSON structure produced by EXTRACT_SOURCE:
    - object: "info_sources"
    - sources: array of { object: "source", type: "SAP code and development: <file>", full_text: "<payload>" }

---

Please provide the answer to Question 6 so we can finalize the documentation:
6) What formats are accepted for trans_req? Please confirm and/or provide examples for:
- Object name (e.g., PROG report name, CLAS class name, INTF interface name, TABL table name)
- Package name (DEVC)
- Transport request number (TRKORR format, e.g., DEVK9XXXXX)
If there are additional accepted identifiers or prefixes, please list them.