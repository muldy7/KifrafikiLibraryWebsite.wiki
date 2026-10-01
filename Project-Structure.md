# How the Website is Built 
The Django framework organizes the functional parts of the website into apps, with each app being in charge of something different. Each app then includes three things: 1. views, which coordinate the user frontend experience and the python code working in the background; 2. models, which are database models that store whatever is necessary for the app's function; 3. templates, which are written with html, JavaScript, and css code to build what the website actually looks like. Each app also has other files like `urls.py`,`forms.py`, and `services.py` which are part of Django experience and are better explained in the [Django Documentation](https://docs.djangoproject.com/en/6.1/). 

This website is currently built with the following apps:
1. accounts - for handling users that login to the website
2. core - for handling the basic functions of the website like the home and about page. 
3. dictionary - for story all the Swahili words on the website
4. site_content - for creating and storing the reading content (articles, stories, lessons, etc.) for the website
5. vocabulary - for creating and storing user's vocabulary lists 

Each of these apps are explained in greater detail in their own sections. 

[in progress]