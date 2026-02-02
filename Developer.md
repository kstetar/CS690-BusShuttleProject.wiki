This document focuses on how to replicate the development environment for this project.

### SDKs & Tools
* Install .NET SDK Version 10 [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or through packages in your Linux distro
* Install Git from the official page [GIT](https://git-scm.com/) or through packages in your Linux distro

### Clone the repository in your local environment
* Run the following command to clone
     * `git clone https://github.com/kstetar/CS690-BusShuttleProject`

### Testing
* CD  into the solution folder
     * `cd BusShuttleProject`
* Run the test command
     * `dotnet test`

If the tests pass, you have successfully prepared the development environment.

### Running
* Go inside the project directory
     * `cd BusShuttleProject` into solution folder
     * `cd BusShuttle` into project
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
     * `dotnet publish`
     * Copy/Paste `stops.txt` file to the publish folder noted in the command output
     * `zip -r BusShuttleProject.zip *` in Linux or 
     * `tar -a -cf BusShuttleProject.zip *` in PowerShell to create a zip of executables
* Create a new release in GitHub with the appropriate version number and notes
