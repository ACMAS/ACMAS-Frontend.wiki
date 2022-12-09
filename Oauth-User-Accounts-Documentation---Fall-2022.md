MAKE SURE TO READ THE USER ACCOUNTS DJANGO DOCUMENTATION PAGE AS WELL IF YOU ARE DEVELOPING FOR THE USER ACCOUNTS

This past semester, the User Accounts team worked on 2 separate paths for creating User Accounts for ACMAS.

First, we started with Django-Oauth2, specifically using https://django-oauth-toolkit.readthedocs.io/en/latest/getting_started.html this tutorial. Our biggest blockers were that the team was relatively inexperienced with Django, and deciding on what we were doing and what to use was a struggle. We had a problem specifically with the Authorization Grants through an Authorization Code https://django-oauth-toolkit.readthedocs.io/en/latest/getting_started.html#authorization-code . 

While the tutorial is good for the basic setup, more advanced knowledge about how users and user accounts work through Django and Oauth2 is needed to continue that tutorial. We did research with the Ouath2 framework, specifically through https://www.rfc-editor.org/rfc/rfc6749 , which I would recommend reading through before working through the Oauth2 Tutorial.

Because of our lack of experience, we decided to go with a different path, using a similar framework, Django All-Auth. Specifically, we worked with another tutorial https://www.youtube.com/watch?v=GQySb3W2feo&t=390s , which has a more straightforward guide to how to set up things with Google and how that works. They use the resources https://django-allauth.readthedocs.io/en/latest/index.html and https://python-social-auth.readthedocs.io/en/latest/. Even if you don't use All-Auth and try to go back to the Oauth2-Django tutorial, watching the youtube video is helpful, because to actually have the ability to sign on with google, you have to register ACMAS with Google and also give them some google accounts for testing on their database. This part of the tutorial was done individually on one of the team member's personal GitHub accounts, so if this path were taken, it would also have to be started from the beginning. 

Going forward, it is up to the developer's discretion whether they want to continue with the Oauth Authentication, which provides a more secure, and easy-to-use system, or to go with Django's built-in Users, have that functionality working, and then work on other account sign-in. More about the Django Users integration into the ACMAS system can be found in the other user accounts wiki documentation. 

In general, most of the framework for Django, as well as Oauth2 users is there in the ACMAS system with the User Accounts branch. However, connecting with the database, as well as outside providers, was what became difficult. 

