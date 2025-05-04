This page documents the Contact system’s Model-View-Controller (MVC) structure in the FreeUKGen application. The Contact system allows researchers to contact the project team using the "Contact Us" form. Researchers can contact the team for Data Questions, Website Problems, Volunteering Questions, Genealogical Questions, Enhancement Suggestions, or General Comments.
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
## Model
The Contact Model represents a user-submitted message or report.
### Attributes
|Field|Type|Default|Explanation
|----------|------|----|---|
|:body|String||Content of the contact|
|:contact_time|DateTime||time of Contact|
|:name|String||Name of user
|:email_address|String||Email address of the user|
|:county|String|||
|:session_id|String|||
|:problem_page_url|String|||
|:previous_page_url|String|||
|:contact_type|String|||
|:github_issue_url|String||
|:github_comment_url|String||
|:github_number|String||
|:session_data|Hash||
|:screenshot|String||
|:record_id|String||
|:entry_id|String||
|:line_id|String||
|:contact_name|String|nil |
|:query|String||
|:selected_county|String # user-selected county to contact in FC2||
|:fc_individual_id|String||
|:identifier|String||
|:screenshot_location|String||
|:census_year|String||
|:data_county|String||
|:place|String||
|:civil_parish|String||
|:piece|String||
|:enumeration_district|String||
|:folio|String||
|:page|String||
|:house_number|String||
|:house_or_street_name|String||
|:contact_action_sent_to_userid|String|nil|
|:copies_of_contact_action_sent_to_userids|Array|[]|
|:archived|Boolean| false|
|:keep|Boolean| false|
