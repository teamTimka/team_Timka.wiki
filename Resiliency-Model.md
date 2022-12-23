# Component Interaction Diagram

![image](https://user-images.githubusercontent.com/47561214/208996003-db1f6d19-e1f0-4515-a290-4af796b194f9.png)


# Resiliency Model

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-f0c89019-7fff-195e-3df9-807a07a456dc"><div dir="ltr" style="margin-left:0pt;" align="left">

ID | Interaction | Interaction description
-- | -- | --
1 | User - SPA application | All of the user's interactions with the website.
2 | Components - Services | Components use services to connect with the backend.
3 | User Service - Authentication Service | Services are connected and depend on each other
4 | User service - Authentication app | User service connects with the authentication app to handle registration and login.
5 | User service - Core app | User service connects with the core app to handle user interactions - all UI user and admin actions - add, editing, deletions.
6 | All crucial services for different program parts - LNU app | All the services use the LNU app module to handle creations, editing, or deletions.
7 | Core app - Database | Core app connects to the database to perform user edits.
8 | LNU app - Database | LNU app connects to the database to perform all the action with specific object
9 | Authentication app - Database | Auth app connects to the database to create a user and to perform authentication.

</div></b><!--EndFragment-->
</body>
</html>


# Resiliency Model (discover)
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cdeaf263-7fff-8875-9a37-b5ed523faa5a"><div dir="ltr" style="margin-left:0pt;" align="left">

No | Interaction ID | Interaction Name | Failure Short Name | Failure Description | Response
-- | -- | -- | -- | -- | --
1 | 1 | User -  Components | SSL certificate error | An error occurs when the browser cannot verify the SSL certificates returned by the server. | Browser blocks the website and warns the user that the website cannot be trusted as shown below. These warnings will negatively impact the user’s website trust.
2 | 5 | User Service - Core App | Service unreachable | Core App won’t be able to reach service if the last will loose connection or will be turned off. | All requests which require UserService won’t be handled.
3 | 6 | Services - LNU App | Service unreachable | LNU App won’t be able to reach service if the last will loose connection or will be turned off. | All requests which require any of the Service won’t be handled.
4 | 4 | User Service - Auth App | Bad auth: Authentication | Entered incorrect credentials | User is not logged in
5 | 2 | Components - Services | LNU credentials expire | We can not establish a connection with LNU if credentials will expire after a certain amount of time | API Gateway (which is a proxy  server) can not proceed with the  request and send/receive messages from the pool
6 | 8 | LNU App - LNU Database | No space left on disk | We won’t be able to create new events if server won’t have enough memory | Errors for any create event request, reading events will work as usual
7 | 7 | Core App - LNU Database | Database unreachable | We may lose access to DB due to connectivity issues | Service won’t be able to write new changes to DB but will be able to handle read requests with precached info
8 | 9 | Auth App - LNU Database | No space left on disk | We won’t be able to create new user | Errors for creating user

</div></b><!--EndFragment-->
</body>
</html>

# Resiliency Model (rate)
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7d21679b-7fff-614b-d9f6-220bb77be9bf"><div dir="ltr" style="margin-left:0pt;" align="left">

№ | Effects | Portion affected | Detection | Resolution | Likelihood | Rate
-- | -- | -- | -- | -- | -- | --
1 | No noticeable effect | Less than 2% | Less than 5 minutes | Between 5 min and 45 min | Less than once a year | 4
2 | Major impairment of core functionality or data loss | More than 50% | Between 5 min and 15 min | Between 5 min and 45 min | More than once a year | 96
3 | Major impairment of core functionality or data loss | More than 50% | Between 5 min and 15 min | Between 5 min and 45 min | More than once a year | 96
4 | No noticeable effect | Less than 2% | Less than 5 minutes | Less than 5 minutes | More than once a month | 4
5 | No noticeable effect | Less than 2% | Less than 5 minutes | Less than 5 minutes | More than once a month | 4
6 | Major impairment | More than 50% | Less than 5 minutes | Between 5 min and 45 min | More than once a year | 96
7 | Major impairment | More than 50% | Less than 5 minutes | Between 5 min and 45 min | More than once a year | 96
8 | No noticeable effect | Less than 2% | Less than 5 minutes | Less than 5 minutes | More than once a year | 20

</div><br /></b><!--EndFragment-->
</body>
</html>