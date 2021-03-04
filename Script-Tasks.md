## Document Templates
To dynamically generate a Word document from a template, add a Script Task with an Inline Script expression:

```complete_template('template_file_name.docx' irb_document_code)```

Replace `template_file_name.docx` with your template file name. You may add new templates to a workflow specification using the "Upload Template File" button in the Configurator.

## Task Data
Use Jinja template syntax to display data gathered in a particular workflow task.

## Images
If a workflow specification contains a form field that allows users to upload image files, you may display those files in a Word template using the following syntax:

```complete_template('template_file_name.docx', irb_document_code [form_field_id_1,form_field_id_2]```

Replace `form_field_id_1,form_field_id_2` with a comma-delimited list (with _**no spaces**_) of the fields you'd like to display in the Word document. The images will be available within the document template in a dictionary called `images`. The image file IDs will be available in a list if you used a `files` (multiple file) uploader, and as a single ID for a `file` (single file) uploader.

For multiple-file uploader field:
```
{% for image_id in form_field_id_1 %}
{{ images[image_id].image }}
{% endfor %}
```

For a single-file uploader field:
```
{{ images[form_field_id_2].image }}
```

## Email Messages
Sends an email to the one or more recipients.

```email('My Email Subject', "dhf8r@virginia.edu", pi.email)```

The first argument is the subject of the email, all subsequent arguments should be email addresses in quotes, or variables containing an email address or a list of email addresses.

The Element Documentation for the Script Task will be parsed as Markdown/Jinja and will make up the body of the email message you want to send.

In non-production environments, the email will be delivered to a shared mailtrap account that authorized users can check to see if the generated email looks correct. Access to mailtrap can be requested from the current development team. https://mailtrap.io/


## Is File Uploaded
It is possible to detect if a file has been uploaded for the current study, using the code in the Documents reference file. For example:

```is_file_uploaded('Consent_AdultParentalPermission')```

would return true if the Adult Parental Permission Consent form has been uploaded during any workflow related to the current study.

## Study Access / Personnel
It is possible to allow more than the owner of a workflow to log in and complete workflow tasks.
To do add a new study assosciate, you can call:

```update_study_associate(uid='sbp3ey',role='Unicorn Herder',send_email=False, access=True) ```
The role is for information purposes only, and can be anything.  setting send_email to True will mean that all correspondence directed at the study owner will also be sent to this associate.  

Be sure to set the access to true for this to have any effect on their ability to log in and see a study.  You can set this to false to remove a users ability to edit workflows.

### Updating / Removing associates
You can modify the list of all associates in one call by sending in an array to this command:
```update_study_associates([{'uid':'sbp3ey','role':'Unicorn Herder', 'send_email': False, 'access':True}]) ```
Calling this with an empty array will clear out all users associated with a study.

### Retrieving a list of Associates
Returns all people associated with the study - Will always return the study owner as associated
example : 
```get_study_associates() => [{'uid':'sbp3ey','role':'Unicorn Herder', 'send_email': False, 'access':True}] ```

### Check for a specific associate
Returns person assocated with study or an error if one is not associated.
example : 
```get_study_associate('sbp3ey') => {'uid':'sbp3ey','role':'Unicorn Herder', 'send_email': False, 'access':True}```

## LDAP
Attempts to create a dictionary with person details, using the provided argument (a UID) and look it up through LDAP.  If no UID is provided, then returns information about the current user.
Examples: supervisor_info = ldap(supervisor_uid)   // Sets the supervisor information to ldap details for the given uid."
