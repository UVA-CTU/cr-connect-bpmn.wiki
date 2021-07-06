## Overview
The management of documents to be sent to the IRB and other stakeholders is one of the key requirements for CRC2.  To facilitate this requirement, several customizations were made to allow the BPMN standard to easily handle document management, i.e.m the defining, configuration, adding and removing of documents in the application.  The sections below describe these customizations generically.  Further specific applications of these customizations can be found in the many workflows which involve document management.

## irb_documents.xlsx
A Reference File named irb_documents.xlsx was created to allow Support users to maintain a list of all current and past IRB Pro categories, as well as non-IRB Pro categories.  The primary column used by the application in this spreadsheet is the first column labeled as `code`.  The value in the `code` column result from a manual concatenation of the subsequent three columns: `category1`, `category2` and `category3`.  The remaining columns in the spreadsheet were added for specific reasons as described in the sections which follow.  All added columns and the data stored in them are available in Task Data when study_info(documents") is executed.
### who_uploads?
Allows the Configurator to designate which CRC2 user will be uploading each document category.  The list of options includes:
- N/A - specifies that category of documents is not uploaded in CRC2.  Primarily used for IRB Pro categories which are out of scope for CRC2.
- Committee Member - specifies that one Committee Member, either individually identified or from a list of individuals who may upload documents, usually associated with an approval process.  Who is allowed is controlled by BPMN lanes.
- CTO - someone from the Clinical Trails Office will upload.  This is similar to the Committee Member upload.
- Study Team - anyone Associate who was grated access to the application 
- System - the application will upload the document after it generates it in the workflow.
### zip_if_uva_irb

### locked_if_uva_irb
### zip_if_non_uva_irb
### locked_if_non_uva_irb
### has_version_date
### has_description
### has_language
### workflow
### id
### description