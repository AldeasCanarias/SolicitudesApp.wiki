# SolicitudesApp

## Information

This is a Request Management System made for Aldeas Infantiles SOS Canarias. It's made for manage the fabrication requests of diferent work groups.

It can store different categories and subcategories for the fabrication requests and it have a validation system to aprove or reject them.


## Features

SolicitudesApp v0.1 includes:
* Create new requests for different work groups.
* View request details.
* A validating, aproving or rejecting system for high level users.
* User management.
* Optional file attachment.
* Admin Panel.
* Possibility to write comments.
* Check and modify the request status.
* Costs table to keep track of all the costs of the fabrication process.


## Instalation

1. Upload the project files to your server (must support PHP).
2. Import "solicitudesapp.sql" to your MySQL database. 
3. Update "config.php" and include your database credentials.
4. Default administrator credentials are USER: admin PASSWORD: admin.
5. Create a new administrator user and delete default one for security reasons.
5. Enjoy your request management system :)


## User categories

* Level 1 (Admin): Permission to access all normal menú options and admin panel.
* Level 2 (Director Territorial): Same permissions as Level 3 users plus requests aproval permissions.
* Level 3 (Director de Proyecto): Can validate requests.
* Level 4 (Grupo de Trabajo): Special users that can recieve requests. They can only see requests made for them.
* Level 5 (Usuario): Can see all requests and can add new ones.

Every user (except for Level 4) can edit or delete requests made by their own, but only if it had not been aproved or validated.


## Admin Panel 

The admin panel can only be seen by Level 1 users. It can:

* Manage users and passwords.
* Manage work teams.
* Access to deleted requests.


