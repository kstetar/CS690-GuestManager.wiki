This document focuses on how to replicate the development environment for this project.

### SDKs & Tools
* Install [.NET SDK Version 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or through your package manager
* Install Git from the [official page](https://git-scm.com/) or through your package manager

### Clone the repository in your local environment
* Run the following command to clone
     * `git clone https://github.com/kstetar/CS690-GuestManager`

### Testing
* CD  into the solution folder
     * `cd GuestManager`
* Run the test command
     * `dotnet test`

If the tests pass, you have successfully prepared the development environment.

### Running
* Go into the project directory
     * `cd CS690-GuestManager/GuestManager`
* Run the application
     * `dotnet run`

### Development
The repository is protected so you cannot directly commit to the branch.  To contribute to the project, please follow these steps:
* Create a branch
* Make your changes
* Test locally to ensure they pass
* Commit/Push your branch
* Create a Pull request

### Release
* Inside the solution directory
     * `dotnet publish -c Release`
     * Navigate to the publish folder: `bin/Release/net10.0/publish/`
     * `zip -r GuestManager.zip *` in Linux or 
     * `tar -a -cf GuestManager.zip *` in PowerShell to create a zip of executables
* Create a new release in GitHub with the zip file, appropriate version number, and notes
