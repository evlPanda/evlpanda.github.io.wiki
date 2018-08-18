Because (for now) PeopleSoft have built the Approval Workflow Engine on top of the plain, old Workflow it uses the plain, old workflow tables.

To clear out all Approvals for a user do:

`update psworklist set status = '3' where userid = 'yourUserID';`