This page will go into deploying the ACE server specifically.  
(To fulfill the database requirement, please see the instructions on the [ACE Hosting](https://github.com/ACEmulator/ACE/wiki/ACE-Hosting#database) page)

ACE can be deployed in two different ways.
1. Using precompiled binaries obtained from a release, or a different build computer
2. Building the binaries on the host from a local source repository.

Both scenarios share some common prerequisites.

Create the following directories:
* C:\ACE\Dats
* C:\ACE\Logs
* C:\ACE\Server

Copy the following files to the "C:\ACE\Dats" folder:
* client_cell_1.dat
* client_local_English.dat
* client_portal.dat

Note: The .dat files above can be obtained in your Asheron's Call client folder. 
   
## Method 1. Using Precompiled Binaries
1. Download and install the latest [.NET Runtime 5.0.x, Windows x64](https://dotnet.microsoft.com/download/dotnet/5.0) if you don't already have it.
    * You do not need the full SDK if you're using precompiled binaries.
2. Download the latest [ACE Server Binary](https://github.com/ACEmulator/ACE/releases/latest). Extract and/or copy the ACE server binaries to "C:\ACE\Server"
    * The file "C:\ACE\Server\ACE.Server.exe" should now be present

   
   
## Method 2. Building your own binaries locally
1. Download and install the latest [SDK 5.0.x, Windows x64](https://dotnet.microsoft.com/download/dotnet/5.0) if you don't already have it.
    * This includes the runtime necessary to run the server
2. Download your ACE source repository.
    * The latest official master can be found [here](https://github.com/ACEmulator/ACE/archive/master.zip).
    * Create a separate directory for your code repository, for example: "C:\ACE\Repository"
3. Locate the file "Config.js.example" and copy it to "Config.js"
    * This may be in a path like ".\Source\ACE.Server\Config.js.example"
    * You don't need to edit this file now. We will edit it later.
4. Open a command prompt and navigate to the directory that contains the ACE.sln
    * This will likely be in the root of your repository
5. Build the server files with the following command
    * dotnet build ace.sln --configuration Release --output C:\ACE\Server\

   
   
## Configuring the Server (Host)
* Host specific configuration is done via the Config.js file.
* Logging is configured via the log4net.config file.

### Edit the "C:\ACE\Server\Config.js"
* If you don't have an existing Config.js, you'll need to start fresh by copying over the "Config.js.example" to a new file named Config.js.
* If your distribution does not contain a Config.js.example, you can obtain the latest one from [here](https://github.com/ACEmulator/ACE/blob/master/Source/ACE.Server/Config.js.example).
* This file is very well commented. Please read the comment for each property. Configuring the server properly can make a big impact on both server performance and performance troubleshooting.

### Edit the "C:\ACE\Server\log4net.config"
* If your distribution does not contain a log4net.config, you can obtain the latest one from [here](https://github.com/ACEmulator/ACE/blob/master/Source/ACE.Server/log4net.config).
* Locate the following line:
  * \<file value="ACE_Log.txt" />
  * and replace it with
  * \<file value="C:\ACE\Logs\ACE_Log.txt" />

   
   
## Running the Server
Start the server with the following commands:
* "C:\ACE\Server\ACE.Server.exe"

   
   
## Connecting to the Server
Please continue the installation instructions [here](https://github.com/ACEmulator/ACE/wiki/ACE-Hosting#connecting-to-the-server) on the ACE Hosting page.