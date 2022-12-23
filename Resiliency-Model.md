# Component Interaction Diagram
![image](https://user-images.githubusercontent.com/47561214/208996003-db1f6d19-e1f0-4515-a290-4af796b194f9.png)

# Resiliency Model
![image](https://user-images.githubusercontent.com/47561214/208995838-e5f1eaf2-d03b-4d6b-95e8-5e657acb8442.png)

# Resiliency Model (discover)
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cf28ea65-7fff-3fa4-2bdc-ce8e1e120aaa"><div dir="ltr" style="margin-left:0pt;" align="left">

No | Interaction ID | Interaction Name | Failure Short Name | Failure Description | Response
-- | -- | -- | -- | -- | --
1 | 1 | User -  Components | SSL certificate error | An error occurs when the browser cannot verify the SSL certificates returned by the server. | Browser blocks the website and warns the user that the website cannot be trusted as shown below. These warnings will negatively impact the user’s website trust.
2 | 5 | User Service - Core App | Service unreachable | Core App won’t be able to reach service if the last will loose connection or will be turned off. | All requests which require UserService won’t be handled.
3 | 6 | Services - LNU App | Service unreachable | LNU App won’t be able to reach service if the last will loose connection or will be turned off. | All requests which require any of the Service won’t be handled.
4 | 4 | User Service - Auth App | Bad auth: Authentication | Entered incorrect credentials | User is not logged in
5 | 2 | Components - Services | LNU credentials expire | We can not establish a connection with LNU if credentials will expire after a certain amount of time | API Gateway (which is a proxy  server) can not proceed with the  request and send/receive messages from the pool
6 | 8 | LNU App - LNU Database | No space left on disk | We won’t be able to create new events if server won’t have enough memory | Errors for any create event request, reading events will work as usual

</div></b><!--EndFragment-->
</body>
</html>
[Follow link please](https://github.com/teamTimka/team_Timka/blob/main/ResiliencyModel/Resiliency%20Model%20(discover).pdf)

# Resiliency Model (rate)
[Follow link please](https://github.com/teamTimka/team_Timka/blob/main/ResiliencyModel/Resiliency%20Model%20(rate).pdf)
