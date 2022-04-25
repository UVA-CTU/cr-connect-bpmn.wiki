### Initialize
- Complete all required workflows
  - IRB Submission Category is available

#### PB Mock
-  Open PB Mock IRB Info for study to be tested
  - Clear any data previously entered, if needed
  - Set `STATUS / DETAIL` to `Error / Study not downloaded to IRB Online`, if needed

#### Study Toolbox
- Set Study Status to `In Progress`, if needed
- Set Study Progress Status to `Ready for Pre-Review`, if needed

#### Study Dashboard State

### Execute Process
- Run IRB Pre-Review Submission workflow
  - CRC2 creates Word version of Document Submission Form
  - Download Word version of Document Submission Form and saves (exports) as PDF
  - Upload PDF version of Document Submission Form
  - Click Save

#### Study Dashboard State
Study Progress updates to `Ready for Pre-Review`
Workflow `IRB Submitted for Pre-Review Status Check` is visible to Admins Only and started


ready_for_pre_review	Ready for Pre-Review
submitted_for_pre_review	Submitted for Pre-Review
in_pre_review.	In pre-Review
returned_from_pre_review	Returned from Pre-Review
resubmitted_for_pre_review	Resubmitted for Pre-Review
pre_review_complete	Pre-Review Complete
agenda_date_set	Agenda Date Set
approved	Approved
approved_with_conditions	Approved With Conditions
deferred	Deferred
disapproved	Disapproved
