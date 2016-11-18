#How to Run
To tun the server side of the application you just hit the run button on netbeans.

>The application starts on http://localhost:8080

>On startup the application loads the import.sql which is located in the resource directory. This file contains some dummy rows of the database (for example "user accounts")

#Authentication
To use the server API the user has to login.

##Requirements
To interact with the server API directly it is recommended to use **POSTMAN** (chrome extension)

###1. Requests login
Perform **POST** at **/auth/login** providing the user credentials in **JSON** format
>{
>    "username": "admin",
>    "password": "admin"
>}

###2. Get the token
After the authentication request the server responds with a token (if the login was successful).

>Store this token for later use

###3. Request a resource
Now to make a request you have to provide the previous token as **Header**

>example: 
>
>Authorization: eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJhZG1....wcpchm_aS85K4ib3JA
