The `archive` action in the ContactsController is responsible for archiving a specific contact record. This action used by project team to mark a contact as archived after it has been reviewed or addressed.
> <strong>The following roles have access to `archive` action:</strong><br>
> contacts_coordinator, county_coordinator, country_coordinator, volunteer_coordinator, data_manager, technical, system_administrator, project_manager, executive_director, publicity_coordinator, genealogy_coordinator,engagement_coordinator, website_coordinator, general_communication_coordinator.<br>
## Parameters
* params[:id]: ID of the Contact to be archived
* params[:source]: Optional parameter used to determine the redirection path.
## Method details:
1. Finds the contact: The methods finds the contact using the`:id` parameter.
2. Handle missing contact: If the contact is not found, action redirects to Contacts index page with "The contact was not found" flash notice.
3. Archive the contact: Contact and all its replies are archived by setting the `archived` flag to true.
4. Set flash notice: 'Contact archived'
5. Redirect after archiving: The `return_after_archive` handles the redirection to show/index path using `:show` parameter
##Flowchart
## Error handling
Members are notified if the contact is not found, making the action safe to call even if the contact does not exist.

