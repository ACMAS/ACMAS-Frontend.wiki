## User Authentication

This semester I was able to implement basic user accounts using the Django framework, this allows for creation of users, changing passwords, as well as login/logout functionality. This has been well tested and merged to main. The login/signup forms are located in forms.py where they can be customized based on the user model in models.py. 

A few good things to know for future development:
* Within views.py, in order to restrict a page to only logged in users use the `@login_required` tag above any `def` statement for a page
* In order to show/hide elements in HTML based on if a user is logged on:
* `{% if user.is_authenticated %}{% block if %}` your if code here  `{% endblock %} {% else %} {% block else %}` your else code here `{% endblock %}`
* These can additionally be modified to restrict to user groups such as for functionality only usable by members of APO

## Admin Portal

The admin portal has also been implemented and merged into main. Database Models and additional functionality can be added to the admin.py file. In order to access this portal, the creation of a superuser is required. The superuser is extremely useful for monitoring database operations including the Moderation Queue as well as User management (User Groups, Banning, Password Changing, Username Changing). In order to create a superuser use the following steps.
* Navigate to the directory containing manage.py
* Run the command `python manage.py createsuperuser`
* Enter the credentials for your user
* Run the server using `python manage.py runserver`
* Navigate to http://127.0.0.1:8000/admin
* Log in using the newly created credentials

## Moderation - UNFINISHED

I was able to begin, but unfortunately not complete Moderation functionality on the [Moderation_New](https://github.com/ACMAS/ACMAS-Frontend/tree/Moderation_New) branch. This branch has a Moderation Queue, in which all users that are not a member of the group APO (ask Jacob for details), when uploading a file or uploading manually, the question is uploaded into the Admin portal moderation queue, in this, superusers can use the functionality that is implemented to accept or reject questions within the queue. Accepting moves the file into the live questions directory and accessible to all users. Rejecting deletes the file. Unfortunately, there are three major requirements that are still un-implemented for moderation. Currently the moderators user group do not have access to the admin portal, additionally they need the ability to either view questions within the admin portal using the PDF reader or download the file directory (although this is a security risk). Finally, the moderators need to be notified on their ACMAS home page once a file is added into the queue. 

## Contact

If there are any questions on implementation, feel free to msg me at @matthewglanz on Discord!

