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
## Methods
### Controller Methods
<h4>archive</h4>
<details>
  <summary>Details</summary>
  The <code>archive</code> method is a management action that marks a contact as archived.
  This method is common to FreeREG and FreeCEN. <a href="https://github.com/FreeUKGen/MyopicVicar/wiki/Contacts-Controller-Action:-archive">Further Details</a>
</details>
<h4>report_error</h4>
<details>
  <summary>Details</summary>
  <p>The <code>report_error</code> method is a controller action that handles data problem reports from users in FreeREG and FreeCEN.</p>
</details>
