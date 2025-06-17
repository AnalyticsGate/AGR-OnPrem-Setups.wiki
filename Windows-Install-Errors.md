## I get the following error message during installation. How can I fix this?

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/NETRuntimeError.png" alt="AnalyticsGate Reporting">
</p>

AnalyticsGate OnPrem Reporting requires the .NET Framework, this requires a newer C++ Framework for older Windows versions.<br>
Download and install the Microsoft Visual C++ Redistributable (X64) from the following link.<br>
Link: https://aka.ms/vs/17/release/vc_redist.x64.exe

You can find more information under the following link.<br>
Link: https://docs.microsoft.com/de-de/dotnet/core/install/windows?tabs=net60#additional-deps

---

## I get the following error message when I start the service in a console to debug it. How can I fix this?

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/DifferentVersions.png" alt="AnalyticsGate Reporting">
</p>

AnalyticsGate OnPrem Reporting requires .NET Runtime 6 and ASP.NET Core Runtime 6 to run in the same version. Microsoft always ships both with a version upgrade.

This means that if the .NET Runtime version is 6.0.3 and the ASP.NET Core Runtime is 6.0.4, the services will not run because the ASP.NET Core Runtime does not consider the .NET Runtime to be compatible. 

Please download and install ASP.NET Core Runtime 6.x.x and .NET Runtime 6.x.x in the same 64 bit version. See the following screenshot.

The runtimes can be downloaded here.<br>
Link: https://dotnet.microsoft.com/en-us/download/dotnet/6.0 

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/DownloadRuntimes.png" alt="AnalyticsGate Reporting" height=620px>
</p>

---

## My username and password are correct why do I get an error message?

If your Qlik service user is not in the administrators group, we cannot determine whether the user or password is correct, as this query is then denied by Windows.

You can check this by running “gpedit.msc” under "Run" and then under<br>“Computer configuration > Windows settings > Security settings > Local policies > Assign user rights” on the right-hand side, look at the entry “Allow local logon”.<br>If only the Administrators entry is available here, our check will not work.

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/LogonUser.png" alt="LogonUser in gpedit">
</p>

In this case, press “Yes” to continue with the installation.<br>After completing the installation, check whether the “AnalyticsGate OnPrem Connector” service has been started correctly.

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/ServiceRunning.png" alt="Services">
</p>