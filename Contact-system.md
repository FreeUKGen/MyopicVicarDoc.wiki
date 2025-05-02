The Contact system in MyopicVicar allows researchers to get in touch with the project team using the "Contact Us" form. The researchers can contact the team for Data Questions, Website Problems, Volunteering Questions, Genealogical Questions, Enhancement Suggestions or for General Comments.
## Table of Contents
1. General Information
2. Flowchart
3. Methods
## General Information
|Key|Information|
|----------|------|
|URL|[https://www.freereg.org.uk/contacts/new](https://www.freereg.org.uk/contacts/new)|
|Controller|ContactsController|
|Helper|ContactsHelper|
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
<div>
  <h2>Methods</h2>
  <h3>Controller Methods</h3>
  <p>List of Controller Methods:</p>
  1. [archive](https://github.com/FreeUKGen/MyopicVicar/wiki/Contact-system#archive)
  2. [report_error](https://github.com/FreeUKGen/MyopicVicar/wiki/Contact-system#report_error)
  3. convert_to_issue
  4. create
  5. destroy
  6. edit
  7. force_destroy
  8. index
  9. keep
  10. list_archived
</div>

### Controller Methods explanation
<h4>archive</h4>
<details>
  <summary>Details</summary>
The `archive` method is a management action that marks a contact as archived.
This method is common to FreeREG and FreeCEN. 4
</details>
<h4>report_error</h4>
<details>
  <summary>Details</summary>
  The report_error method is a controller action that handles data problem reports from users in FreeREG and FreeCEN.
  <h3>Steps</h3>
  1. Creates a new contact
  2. Collects information about the record.
  3. Pre-fill the contact form with the details. 
</details>
