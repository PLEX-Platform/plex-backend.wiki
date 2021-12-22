# About
This article explains the steps and tools that are necessary in order to get the plex-backend services running.

The backend consist of the following services:

* API (https://localhost:3001)
* Database

## ASP.NET Core ##
We're using the .NET CORE 5.0 SDK. So that SDK needs to be installed on your machine. There currently are no plans to migrate to the 6.0 SDK but it could be something we might consider.  


<details>
    <summary>
        Windows
    </summary>
    <p>
        1.Go to: <a href="https://dotnet.microsoft.com/download/dotnet/thank-you/sdk-5.0.403-windows-x64-installer"> https://dotnet.microsoft.com/download/dotnet/thank-you/sdk-5.0.403-windows-x64-installer </a>
        </br>
        2.Walk through the installer and finish the installation.
        </br>
        3.Verify the installation by opening the <i>"Command Prompt"</i>
        </br>
        4.Type in the command: `dotnet --version`  
    </p>
</details>
 
 <details>
    <summary>
        macOS
    </summary>
    <p>
        1.Go to:<a href="https://dotnet.microsoft.com/download/dotnet/thank-you/sdk-5.0.403-macos-x64-installer"> https://dotnet.microsoft.com/download/dotnet/thank-you/sdk-5.0.403-macos-x64-installer </a>
        </br>
        2.Walk through the installer finish the installation.
        </br>
        3.Verify the installation by opening the <i>"Terminal"</i>
        </br>
        4.Type i the command: `sudo dotnet --version`.
    </p>
</details>

<details>
    <summary>
        Linux(Ubuntu)
    </summary>
    <p>
        1.Open the <i>"Terminal"</i>
        </br>
        2. //If you're running 16.04 Ubuntu LTS or up, you don't need to install "snap" since it is already pre-packaged
        </br>
        3.Run this command: `sudo snap install dotnet-sdk --classic --channel=5.0`
        </br>
        4.After the installation has finished, run this command: `sudo snap alias dotnet-sdk.dotnet dotnet`  so you can invoke the dotnet command from terminal.
        </br>
        5.Run: `sudo nano ~/.bashrc` and you will be able to edit the PATH variables. 
        </br>
        6.Add this to the end of the file: `export DOTNET_ROOT=/snap/dotnet-sdk/current`
        </br> 
        7.Press <kbd> CTRL + X </kbd> to save the changes you made and exit the nano text editor
        </br>
        8.Run the command: `sudo dotnet --info` to verify if the installation completed. If everything went well, it should output the location and version of the dotnet installation
    </p>
</details>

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