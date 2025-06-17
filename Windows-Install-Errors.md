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