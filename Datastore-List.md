# Overview

## Study Datastores
| Key |Workflow(s) Set In|Workflow(s) Get In|
|-----|------------------|------------------|
| sdsPI_ComputingID | Personnel | Study Information |
| sdsDC_ComputingID | Personnel | Study Information |
| sdsPI_ExperienceKey_'PI computing id' | Personnel | Email Variables |
| sdsPI_OrgName | Study Information |  |
| sdsRO_OrgName | Study Information | Dept. Chair Letter, Data Security Plan |
| sdsAO_OrgName | Study Information |  |
| sdsIDE_HolderName | IDE |  |
| sdsIND1_HolderName | IND |  |
| sdsIND2_HolderName | IND |  |
| sdsIND3_HolderName | IND |  |
| sdsProto_OwnerName | Study Information |  |
| sdsProto_OwnerType | Study Information |  |
| sdsExternalFunding | Funding Info | Top Level |
| sdsNonFundedAgreement | Funding Info | Top Level |
| sdsBudget | Funding Info | Top Level |
| sdsBCA | Funding Info | Top Level |
| sdsCTG | Study Information | Top Level |
| sdsMarMat | Study Information | Top Level |
| sdsCOVID | Study Information | Top Level |
| sdsNICU | Study Information | Top Level |
| sdsNonUVA_name | Protocol, Application and Coversheet | |
| sdsProtocol_init | Protocol, Application and Coversheet | |
| sdsProtocol_upld_dt | Protocol, Application and Coversheet | |
| sdsESCRO_email_ids | Protocol, Application and Coversheet | |
| sdsFERPA_email_ids | Protocol, Application and Coversheet | |
| sdsGMEC_email_ids | Protocol, Application and Coversheet | |
| sdsGRIME_email_ids | Protocol, Application and Coversheet | |
| sdsIDS_reminder_id | IDS Approval | |
| sdsIDS_cancel_id | IDS Approval | |
| sds_InitialLaserEmail | Laser Safety Approval | Laser Safety Approval |
| sds_LaserEmailList | Laser Safety Approval | Laser Safety Approval |
| sdsLaser_reminder_id | Laser Safety Approval | Laser Safety Approval |
| sdsLaser_cancel_id | Laser Safety Approval | Laser Safety Approval |
| sdsDC_reminder_id | Department Chair Approval | |
| sdsDC_cancel_id | Department Chair Approval | |
| sdsNICU_reminder_id | NICU Scientific Review Approval | |
| sdsNICU_cancel_id | NICU Scientific Review Approval | |
| sdsPreReview_status | Top Level Workflow |  |

## User Datastores

| Key |Workflow(s) Set In|Workflow(s) Get In|
|-----|------------------|------------------|
| udsPI_ExperienceKey_'PI computing id' | Personnel | Personnel |

## File Datastores

| Key |Workflow(s) Set In|Workflow(s) Get In|
|-----|------------------|------------------|
| fdsStudy_Protocol_Document_ProtocolVersionDate | Protocol et al | |
| fdsStudy_Protocol_Document_ProtocolOwnerID | Protocol et al | |
| fdsStudy_App_Doc_IRB_HSR_Application_Type | Protocol et al | |
| fdsNonUVAIRB_ContinApprNonUVAIRB_nonIRB_Name | Non UVA IRB | |
| fdsStudy_COIManPlan_DateSent | Study | |
| fdsStudy_COIManPlan_PerWhoSent | Study | |
