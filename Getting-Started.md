# About
This article explains the steps and tools that are necessary in order to get the plex-backend services running.

The backend consist of the following services:

* API (https://localhost:3001)
* Database

## Setting up the docker database
### Prerequisites

* <a href="https://docs.docker.com/get-docker/">Docker(latest version)</a>

### Steps
1. Open a command line or powershell window
2. run the following command:
 <kbd>docker run -p 1433:1433 --env ACCEPT_EULA=Y --env SA_PASSWORD=Password123! --name plex-db -d mcr.microsoft.com/mssql/server:2019-latest</kbd>
3. After the downloading has completed the database should be up and running on port 1433
4. if you visit the <a href="http://localhost:1433">url</a> it will show a empty response message this means the db is running on this port.

## Setting up with Visual Studio

### Prerequisites
* <a href="https://git-scm.com/book/en/v2/Getting-Started-Installing-Git">Git</a>
* <a href="https://visualstudio.microsoft.com/">Visual Studio</a>

### Steps
1. Clone the backend repository <a href="https://github.com/PLEX-Platform/plex-backend.git">link</a>
2. Open the solution
3. Set the startup project to PlexBackend.WebApi
4. When the project is running navigate to <a href="https://localhost:3001/swagger/index.html">https://localhost:3001/swagger/index.html</a>

Tips
* If an error is shown when trying to start the application make sure the database is running, see above as to how
* If an error about .net version and targetting make sure your visual studio is up to date
* To check if API is working:
<br/>Use https://localhost:3001/swagger/index.html click one of the API get requests and check for response.

## Setting up with Visual Studio Code

### Prerequisites
* <a href="https://git-scm.com/book/en/v2/Getting-Started-Installing-Git">Git</a>
* <a href="https://visualstudio.microsoft.com/">Visual Studio</a>

### Steps
1. Clone the backend repository <a href="https://github.com/PLEX-Platform/plex-backend.git">link</a>
2. Open the solution
3. Open the terminal and navigate to the PlexBackend.WebApi or right-click the folder and press open terminal
4. In the terminal command line use the command dotnet run

Tips
* If an error is shown when trying to start the application make sure the database is running, see above as to how
* To check if API is working:
<br/>Use https://localhost:3001/swagger/index.html click one of the API get requests and check for response.

## Setting up with Rider

### Prerequisites
* <a href="https://git-scm.com/book/en/v2/Getting-Started-Installing-Git">Git</a>
* <a href="https://www.jetbrains.com/rider/">Rider</a>

### Steps

1. Clone the backend repository <a href="https://github.com/PLEX-Platform/plex-backend.git">link</a>
2. Open the solution
3. Go to Run -> Run or use <kbd>ctrl+alt+shift+r</kbd>.
4. Now select PlexBackend.WebApi not the IIS version.

Tips
* If an error is shown when trying to start the application make sure the database is running, see above as to how
* To check if API is working:
<br/>Use https://localhost:3001/swagger/index.html click one of the API get requests and check for response.