User roles and permissions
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
