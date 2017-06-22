Help posts are pages that are intended to give the user information about how they can use the interface, which steps they have to follow, etc. although can also be used for any purpose (discussion, blog posts,...).

## Help posts properties

Help pages have the following properties:
* A unique identifier
* A unique title (human readable)
* A visibility status, that determines whether it can be visualized or not.
* Content written in markdown and/or HTML.
* A creator and creation date.
* A last editor and last edition date.

## Help posts access and modification

* **Visualization**: Everybody can visualize visible posts, even users that are not registered, and nobody can visualize not visible posts, even admins. They are written using Markdown and/or HTML.


* **Public List of Post**: Regular registered users can access a post lists where they can see which are the visible posts in the system, and search by title. By default, this list is ordered so the more recently edited posts appear at the top.

* **Admin List of Post**: A more complex list of posts, where also the non visible posts appears, can be accessed by admins and users with the _can-list-posts_ permission.

* **Creation**: Admins and users with the _can-create-posts_ permission can create new posts.
* **Edition**: Admins and users with the _can-edit-posts_ permission can edit posts.
* **Deletion**: Admins and users with the _can-remove-posts_ permission can remove posts.


