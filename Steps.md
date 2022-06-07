 ### Initialize
- Complete all required workflows
  - IRB Submission Category is available
  - Study Progress Status should be set to `Ready for Pre-Review`

#### PB Mock
-  Open PB Mock IRB Info for study to be tested
- Clear any data previously entered, if needed
- Set `STATUS / DETAIL` to `Error / Study not downloaded to IRB Online`, if needed
- Click **Submit** button

#### Study Toolbox
- Set Study Status to `In Progress`, if needed
- Set Study Progress Status to `Ready for Pre-Review`, if needed

#### Study Dashboard State
**Study Progress Status** 

![image](https://user-images.githubusercontent.com/54854669/165837269-758a3f87-83e2-4552-8dd4-edf009f6f08a.png)

**IRB Submission Category** 

![image](https://user-images.githubusercontent.com/54854669/165836216-d541cad0-8dc3-4f3b-b039-123108a452f4.png)

### Execute Process
- Run IRB Pre-Review Submission workflow
  - CRC2 creates Word version of Document Submission Form
  - Download Word version of Document Submission Form and saves (exports) as PDF
  - Upload PDF version of Document Submission Form
  - Click **Save** button

#### Study Dashboard State
Study Progress updates to `Submitted for Pre-Review`
Workflow `IRB Submitted for Pre-Review Status Check` is visible to Admins Only and started

#### PB Mock
- Open PB Mock IRB Info for study to being tested
- Add `UVA_STUDY_TRACKING:`
- Add `DATE_MODIFIED:`
- Add `IRB_ADMINISTRATIVE_REVIEWER:`
  - Example: `Joanna Faulconer (jld6p)`
- Set `STATUS / DETAIL` to `Downloaded / Study downloaded to IRB Online`, if needed
- Click **Submit** button

In pre-Review

and irb_info["IRBEVENT"] == "Receipt of New Protocol" (add below when available in PB Mock)
		if irb_info["IRB_STATUS"] == "PreReview Complete New Protocol":

Pre-Review Complete

Investigator Agreement enabled


returned_from_pre_review	Returned from Pre-Review
resubmitted_for_pre_review	Resubmitted for Pre-Review
agenda_date_set	Agenda Date Set
approved	Approved
approved_with_conditions	Approved With Conditions
deferred	Deferred
disapproved	Disapproved
