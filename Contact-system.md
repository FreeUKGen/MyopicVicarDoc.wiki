The Contact system in MyopicVicar allows researchers to get in touch with the project team using the "Contact Us" form. The researchers can reach out to the team for Data Questions, Website Problems, Volunteering Questions, Genealogical Questions, Enhancement Suggestions or for General Comments.
## Table of Contents
1. General Information
2. Flowchart
3. Methods
## General Information
|Key|Information|
|----------|------|
|URL|[https://www.freereg.org.uk/contacts/new](https://www.freereg.org.uk/contacts/new)|
|Controller|ContactsController|
|Models| Contact, Message|
|Mailer| UserMailer|
|Database| MongoDB|

## Flowchart

```mermaid
graph TD;
    A[User submits Contact us form]-->B[Validate Contact];
    B-->C[Valid Contact]
    B-->D[Invalid Contact]
    C-->E[Deliver the contact to the respective roles];
    D-->K[Display the error message];
    E-->L[Save contact]
    L-->M[Send Acknowledgement email to user]
```
## Methods
### Controller Methods
List of Controller Methods:
* archive
* contact_reply_messages
* convert_to_issue
* create
* destroy
* edit
* force_destroy
* index
* keep
* list_archived
* list_by_date
* list_by_most_recent
* list_by_name
* list_by_type
* new
* report_error
* restore
* reply_contact
* return_after_archive
* return_after_keep
* return_after_restore
* return_after_unkeep
* select_by_identifier
* set_nil_session_parameters
* set_session_parameters_for_record
* show
* unkeep
* update
### Controller Method explanation
<details>
  <summary>Details of "**archive**" method</summary>
The `archive` method is a management action that marks a contact as archived.
This method is common to FreeREG and FreeCEN. 4
</details>
