## Overview

## Logging
log(level="info", code="metrics", message = "Reviews|Automatic Email|" + ae_name + "|Workflow Started")

## Messages

| Workflow Category | Workflow Group.   | Action                        | Notes                                                 |
|-------------------|-------------------|-------------------------------|-------------------------------------------------------|
| Core              |                   | Start Workflow                | Personnel - Load IRB Personnel                        |
| Core              |                   | End Workflow                    | Personnel - Log Metrics                               |
| Core              |                   | Start Workflow                  | Study Information - Set Study Info and Log Metrics    |
| Core              |                   | End Workflow                    | Study Information - Update Study Info and Log Metrics |
| Core              |                   | Start Workflow                  | ClinicalTrial.gov - Log Start Metrics                 |
| Core              |                   | End Workflow                    | ClinicalTrial.gov - Log End Metrics                   |
| Reviews           | Automatic Email   | Start Workflow                  | Approvals: Automatic Email Start                      |
| Reviews           | Automatic Email   | End Workflow                    | Approvals: Automatic Email Summary                    |
| Reviews           | Automatic Email   | Send "+ae_name+" Email          | Approvals: Send Automatic Email                       |
| Reviews           | Automatic Email   | Don't Send "+ae_name+" Email    | Approvals: Send Automatic Email                       |
| Reviews           | Resubmission      | Start Workflow                  | Approvals: Get Approvals Info                         |
| Reviews           | Resubmission      | Approval Request Email          | Approvals: Send Approval Request Email                |
| Reviews           | Resubmission      | Approval Request Denied Email   | Approvals: Send Denied Email                          |
| Reviews           | Resubmission      | Approval Request Approved Email | Approvals: Send Approved Email                        |
| Reviews           | Resubmission      | End Workflow                    | Approvals: Send Approved Email                        |