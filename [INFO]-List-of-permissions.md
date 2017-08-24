In this page certain permissions are described. Most of the actions can be done by non-registered users, and registered users with no special permissions. However, there are certain permissions that allow users to do specific actions that would be otherwise forbidden. Users belonging to 'admin' group have all the permissions.


## Posts
Every user, registered or not, can see both a list of visible posts and view individual visible posts.
No user, including admins, can see hidden posts, although they can list and modify them.

Special permissions related to help posts are:
* **can-list-posts**: Allows to access the complete mapping list, that includes detailed data and not visible posts. Without it, users will only see a simplified post list.
* **can-create-posts**: Allows to create new posts
* **can-edit-posts**: Allows to edit posts.
* **can-remove-posts**: Allows to remove posts.

By default, regular accounts do not have any of these special permissions.

## Mappings
Every user, registered or not, can see the list of mappings and individual mappings. However, to modify them, certain permissions are needed. 

* **can-create-mapping**: Allows to create mappings.
* **can-edit-mapping**:  Allows to edit existing mappings, to add RML from a template, and to list templates from RML.
* **can-remove-mapping**: Allows to remove mappings (archive them, does not delete completely,is accesible through deleted mapping list).

By default, these special permissions are included in each regular account, and can be disabled individually for any specific account.

## Mappings History

Every user can view a list of previous versions of mappings and a list of deleted mappings. 
However, only admins and users with the *can-remove-mappings-history* can **permanently** delete a mapping from the list of deleted history, therefore completely deleting it from the database.
That permission is not granted to regular users.

### Ontology search
Every account that belongs to the 'account' group (all of them by default) can search for classes and properties in the ontology. However, as the only part of the UI where users can search ontology is the mapping edition, only those that have the *can-edit-mappings* can do this using the UI.

### Extraction
Every user, logged-in or not, can extract a mapping.