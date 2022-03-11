## Beta - Phase I
### Goal
- All workflows needed for IRB submission completed and ready to use
  - Includes Study Dashboard menu state based on PB cover sheet
- CRC Support will create scenarios for adequate coverage of key workflow
### Assumptions
- UVA IT will deploy an instance for use that will be attached to PB in the IRB Sandbox
- Does not include fixes due to Git and _expression releases
- Performance issue has been addressed
### Need to Complete
**Core Information**
- [x] Library - Start and End workflows
- [ ] Ready for workflow testing and text review by UVA
  - [x] Personnel
    - [x] All access groups
    - [x] Boolean Form Fields not loading or loading slowly - Ticket #627
  - [ ] Study Information
    - [ ] Blood Bank email check (ask if send again)
    - [ ] Summary
      - [x] Study Information 500 error - Ticket #628
      - [x] Blood Bank email date
  - [x] ClinicalTrials.gov
  - [x] IDE
  - [x] IND
    - [x] Shared Sponsor Enum workflow
  - [x] Ancillary Services

**Documents for IRB**
- [x] Library - Start and End workflows
- [x] DocZip issue - Ticket #625
- [ ] Ready for workflow testing and text review by UVA
  - [x] Protocol, Application & Cover Sheet
  - [x] Data Security Plan
  - [x] Consent Documents
    - [x] End Event Summary - Not displaying Ancillary Docs
  - [x] Drug/Deview Documents
  - [x] Ancillary Documents
  - [x] Form Documents
  - [xa] non-UVA IRB Documents
  - [ ] CTO Review

**UVA Compliance Reviews for IRB**
- [ ] Ready for workflow testing and text review by UVA
  - [x] Department Chair
  - [x] Blood Bank Approval
  - [x] ESCRO Approval
  - [x] FERPA/SBS Approval
  - [x] GMEC Approval
  - [x] GRIME Approval
  - [x] IDS Waiver Application
  - [x] IDS Approval
  - [x] IBC Approval
  - [x] Laser Safety Approval
    - [x] End Event Approval metrics
  - [ ] NICU Committee Approval
    - [x] enum_label() error
    - [ ] approval and denied notes
    - [x] Reminder email error
  - [x] New Medical Device Approval
  - [x] PRC Approval
  - [x] PRC Waiver
  - [ ] RDS-HIRE Approval
    - [ ] Committee Letter
    - [ ] Denied notes
  - [x] RDRC Approval

**Finance**
- [ ] Ready for workflow testing and text review by UVA
  - [x] Finance Information
  - [x] Billing Coverage Analysis
    - [x] Insert PI approval in spreadsheet
    - [x] Reminder emails not working
  - [x] Budget
  - [x] Contract Number and Date
  - [x] External Funding
  - [x] eNFA Confirmation
  - [x] eNFA Number and Date
  - [x] PTAO Entry
  - [ ] Sponsor Funding Source
    - [ ] Needs Summary

**Metrics**
- [x] Log workflow start and end on all Phase I workflows
- [x] Log email sent on all Phase I workflow
- [ ] Improve log view in Study Dashboard

**Instance Configuration**
- [ ] DevOps (set-up instructions) to UVA


<hr>

## Beta - Phase II
### Goal

### Assumptions

## Production Launch
### Goal

### Assumptions

### Need to Complete
**Core Information**
- [ ] Address Phase I issues
  - [ ] Personnel
  - [ ] Study Information
    - [ ] Remove COVID association
**Documents for IRB**
- [ ] Ready for workflow testing and text review by UVA
  - [ ] Recruitment Documents

**Main Dashboard**
- [ ] Study list filter and sort
- [ ] Study Dashboard Approval Workflows UI Update - Ticket #606

**Study Dashboard**
- [ ] Document history

**Documents for IRB**
- [ ] Ready for workflow testing and text review by UVA
  - [ ] Recruitment Documents

**UVA Compliance Reviews for IRB**
- [ ] Ready for workflow testing and text review by UVA
  - [ ] COVID-19 Approval
  - [ ] Marketing Materials Approval
  - [ ] MR Physicist Approval

**Finance**
- [ ] Ready for workflow testing and text review by UVA
  - [ ] Grant Pricing Request

**Submission to IRB**
- [ ] IRB Pro API monitoring
- [ ] Update workflow status based on IRB Pro API monitoring
- [ ] Pre-Review Submission to IRB
- [ ] Read-Only locks
- [ ] Zip files
- [ ] Document submission report

**Metrics**
- [ ] Download filtered and sorted metrics log to spreadsheet
- [ ] Validate that Lori's report can be duplicated

**Support**
- [ ] Ability to add Admins
- [ ] Email history
