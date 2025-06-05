As of version “Qlik Sense Enterprise on Windows November 2024”, a major security vulnerability has been closed.<br>
New settings have therefore been added to the proxy service.<br>
To prevent “Cross-site WebSocket hijacking”.<br>
<br>
To get the communication between AG and Qlik Sense running again, the following must be set up.<br>
Open the file “Proxy.exe.config” which is located under “C:\Program Files\Qlik\Sense\Proxy”<br>
If the value of the “WebSocketCSWSHCheckEnabled” key is set to “true”<br>
The following solutions are then available.<br>

**Solution 1**<br>
A new version of AG Reporting 6.5.1 or higher must be installed.

**Solution 2**<br>
Or you must set this to “false” for a short time.<br>
Setting to “false” is only a short-term solution from a security point of view.<br>
`<add key="WebSocketCSWSHCheckEnabled" value="false"/>`

Restart the Qlik Proxy service.