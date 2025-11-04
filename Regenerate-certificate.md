To recreate a certificate, proceed as follows.

Make sure you still have your original passwords for email servers, API keys, or documents such as PDF or XSLX, as you will need to re-encrypt them.<br>
If you use these options.

1. Beenden Sie den Dienst "AnalyticsGate OnPrem Connector"
2. Delete the two files "serconnector.pem" and "serconnector_private.key" in the directory "C:\ProgramData\AnalyticsGate\AGPR\certificates".
3. Start the "AnalyticsGate OnPrem Connector" service.
4. Go to the directory “C:\ProgramData\AnalyticsGate\AGPR\certificates” and open the file “serconnector.pem” in a text editor.
5. Go to Qlik QMC and select “virtual proxies” -> “ser” by double-clicking.
6. Check the box next to the “Authentication” property.
7. Replace the entire content in the “JWT Certificate” section with the text from the text editor.
8. Save your changes by clicking the “Apply” button.

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-OnPrem-Setups/blob/main/images/Jwt.png" alt="JWT Certificate">
</p>

The certificate issue should now be resolved.