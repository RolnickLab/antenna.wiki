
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
| Basic Member| Can view project information. Can star a Source Image. Project will show under "My Projects". | 
| Identifier | Can create, update, and delete Identifications but only for those created by the user. | 

### Role Auto-Assignment

* Project Manager: Auto-assigned to the project owner upon project creation.

* Basic Member: Auto-assigned to project members when they join a project.


## Managing Roles via Django Admin UI

### Assigning/Removing Roles in Admin UI

#### To Assign a Role:

1. Navigate to the Django Admin Panel:

2. Go to Users (/admin/users/user/)
![image](https://github.com/user-attachments/assets/e34671a7-b520-48c4-92f8-569338648193)



3. Click on the user you want to modify.

![image](https://github.com/user-attachments/assets/e8528e1b-5a95-443d-8237-d448d6bf47ca)


4. Scroll to the Groups section.

Select the permission group with project and  appropriate role (Project Manager, Basic Member, or Identifier).
The groups are name following this format : `{project_id}_{project_name}_{role_name}`
![image](https://github.com/user-attachments/assets/6f6fa5c5-0b56-4dac-97dc-075b92ea4c6e)
<img width="1365" alt="image" src="https://github.com/user-attachments/assets/28eae220-42a8-4620-a966-56748a5527d0" />

5. Click Save.



#### To Remove a Role:

1. Deselect the role from the Groups section.

2. Click Save.

### Object-Level Permissions


#### Assigning Object-Level Permissions via Django Admin

##### To Assign Permissions to a User on a project:
1. Navigate to the Project Page:

Open Django Admin and go to Projects (/admin/main/project/).

2. Select the project you want to manage.
![image](https://github.com/user-attachments/assets/89a80161-4e18-409d-84d8-bed6d77f4bce)



3. Go to the Object Permissions page.
![image](https://github.com/user-attachments/assets/10e3976d-ae28-4281-9aab-7e5c89424f2e)

4. In the Users section, enter the user's email in the User Identifier field and click Manage User.
![image](https://github.com/user-attachments/assets/27214dcd-dcdf-44a0-b92c-640dac69ddca)


5. Select the required permissions.

6. Click Save.



##### To Assign Permissions to a Group on a project:

1. Go to the project's  Object Permissions page.
![image](https://github.com/user-attachments/assets/10e3976d-ae28-4281-9aab-7e5c89424f2e)
2. In the Group section, enter the group name in the Group field and click Manage Group.
![image](https://github.com/user-attachments/assets/dacc4d5f-e4a2-4db0-a242-7e2b79f04947)

3. Select the required permissions.

4. Click Save.




