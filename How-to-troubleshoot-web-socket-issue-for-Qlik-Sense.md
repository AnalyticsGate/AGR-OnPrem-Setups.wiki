As of version “Qlik Sense Enterprise on Windows November 2024”, a major security vulnerability has been closed.<br>
New settings have therefore been added to the proxy service to prevent “Cross-site WebSocket hijacking”.<br>
<br>
To get the communication between AG and Qlik Sense running again, the following must be set up:<br>
Open the file “Proxy.exe.config” which is located under “C:\Program Files\Qlik\Sense\Proxy”<br>
If the value of the “WebSocketCSWSHCheckEnabled” key is set to “true” the following solutions are available:<br>

**Solution 1**<br>
- AG Reporting version 6.5.1 or higher must be installed.

**Solution 2**<br>
- Setting the following key to “false” for a short time is only a short-term solution from a security point of view.<br>
`<add key="WebSocketCSWSHCheckEnabled" value="false"/>`
- Restart the Qlik Proxy service.