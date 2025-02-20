
## Overview

This document outlines the roles and permissions system introduced in the Antenna project. It covers:

* Supported user roles and how to assign/unassign them via the Admin UI.

* Object-level permissions for users and groups.
## Roles & Permissions

The permissions framework provides fine-grained object-level access control for the Project model and its related entities.

### Supported Roles
| Role Name   | Permissions   |
|------------|------------|
| Project Manager |Full control over the project and related entities. Can add, edit, delete all project-related objects.  |
| Basic Member| Can view and update project information. Can star a Source Image| 
| Identifier | Can create, update, and delete Identifications but only for those created by the user. | 

### Role Auto-Assignment

* Project Manager: Auto-assigned to the project owner upon project creation.

* Basic Member: Auto-assigned to project members when they join a project.


## Managing Roles via Django Admin UI

### Assigning/Removing Roles in Admin UI

Navigate to the Django Admin Panel:

Go to Users (/admin/users/user/)
<img width="1719" alt="image" src="https://github.com/user-attachments/assets/a11a1177-5308-473d-ac01-48425e3e0a64" />



Click on the user you want to modify.

<img width="1443" alt="image" src="https://github.com/user-attachments/assets/508aea65-a720-4e68-af16-3ab6c5d0f97c" />

To Assign a Role:

Scroll to the Groups section.

Select the appropriate role (Project Manager, Basic Member, or Identifier).

Click Save.



To Remove a Role:

Deselect the role from the Groups section.

Click Save.
