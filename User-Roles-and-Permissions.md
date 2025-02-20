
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
![image](https://github.com/user-attachments/assets/e34671a7-b520-48c4-92f8-569338648193)



Click on the user you want to modify.

![image](https://github.com/user-attachments/assets/e8528e1b-5a95-443d-8237-d448d6bf47ca)

To Assign a Role:

Scroll to the Groups section.

Select the permission group with project and  appropriate role (Project Manager, Basic Member, or Identifier).
The groups are name following this format : `{project_id}_{project_name}_{role_name}`
![image](https://github.com/user-attachments/assets/6f6fa5c5-0b56-4dac-97dc-075b92ea4c6e)
<img width="1365" alt="image" src="https://github.com/user-attachments/assets/28eae220-42a8-4620-a966-56748a5527d0" />



Click Save.



To Remove a Role:

Deselect the role from the Groups section.

Click Save.
