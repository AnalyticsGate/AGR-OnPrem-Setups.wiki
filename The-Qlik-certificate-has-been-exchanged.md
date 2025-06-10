What needs to be considered here?

If the fingerprint in “config.hjson” has been adjusted, the new fingerprint must be replaced.

To do this, proceed as follows:
1. go to the directory “C:\Program Files\AGOnPremReporting\OnPremConnector”
2. open the file “config.hjson” in a text editor

![ConfigFile](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/ConfigFile.png)

3. scroll to the section “connection:” (near line 50)
4. if the option “sslValidThumbprints” is active, i.e. the comment characters (#) are **not** present unlike in the following picture, then continue with step 5

![ConfigConn](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/ConfigConn.png)

5. click on the "Start" button in Windows and type in “Manage computer certificates”
6. in the window that opens, select “My certificates” -> “Certificates” on the left

![ComputerCertificates](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/ComputerCertificates.png)

7. then double-click on your Qlik certificate (usually it is your own computer/server name)
8. in the window that now opens, click on the “Details” tab and then scroll all the way down to the “Fingerprint” property

![Thumbprint](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/Thumbprint.png)

9. copy the value from the text field.
10. insert the key in the “connection” -> “sslValidThumbprints” -> “thumbprint” area as the value
11. save the file
12. restart the “AnalyticsGate OnPrem Connector” service in the Windows "Services" window

![RestartService](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/RestartService.png)