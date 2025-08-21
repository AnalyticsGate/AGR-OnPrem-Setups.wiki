1. Transfer the portable .zip file to the desktop or any other local location.
2. Extract the .zip file.
3. Rename the unzip folder to "AGOnPremReporting".
4. Copy the unzip folder to "C:\Program Files" or "C:\Programme".
5. Start the Support Console in Folder "C:\Program Files\AGOnPremReporting\SupportConsole\AgSupportConsole.exe", and follow the instructions in the console.
6. Select "4" to install all services manually. Go through the submenu from 1 to 2.
7. Select "12" to install OnPrem environment.
8. Select "9" to install the firewall rules.
9. Select "6" to start all services manually. Go through the submenu from 1 to 2.
10. Select "14" to create a desktop link.

## Important notes

The installation requires the services that are installed to run with administration rights. A service user with administration rights should be set up for that.

On Windows Server 2012 and Windows Server 2012 R2 require the installation of the Microsoft Visual C++ Redistributable package.
[https://aka.ms/vs/17/release/vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)

The .NET Runtime and the ASP.NET Core Runtime in version 8 (.NET8) as 64Bit (x64) are required.  
[https://dotnet.microsoft.com/en-us/download/dotnet/8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

First install the .NET 8 Runtime, then install the ASP.NET 8 Runtime.

The default link to open the management console is [https://localhost:40267](https://localhost:40267)

Inserting text into an old Windows console

![Demo](https://github.com/AnalyticsGate/AGR-Cloud-Setups/blob/main/images/WindowsCMDPaste.png)