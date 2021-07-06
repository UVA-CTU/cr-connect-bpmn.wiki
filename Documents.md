## Overview
The management of documents to be sent to the IRB and other stakeholders is one of the key requirements for CRC2.  To facilitate this requirement, several customizations were made to allow the BPMN standard to easily handle document management, i.e.m the defining, configuration, adding and removing of documents in the application.  The sections below describe these customizations generically.  Further specific applications of these customizations can be found in the many workflows which involve document management.

## irb_documents.xlsx
A Reference File named irb_documents.xlsx was created to allow Support users to maintain a list of all current and past IRB Pro categories, as well as non-IRB Pro categories.  The primary column used by the application in this spreadsheet is the first column labeled as `code`.  The value in the `code` column result from a manual concatenation of the subsequent three columns: `category1`, `category2` and `category3`.  The remaining columns in the spreadsheet were added for specific reasons as described in the sections which follow.  All added columns and the data stored in them are available in Task Data when study_info(documents") is executed.
### who_uploads?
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