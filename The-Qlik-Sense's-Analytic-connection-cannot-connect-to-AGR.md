Since Qlik Sense often has problems with the IPV6 protocol, if you use IPv6 in your company, Qlik Sense may not be able to find AnalyticeGate Reporting.<br>
Since AnalyticeGate Reporting listens to IPV6 and IPV4 and Qlik queries IPv4, problems may arise.<br>
This also depends on the operating system and its preference for IPv6 or IPv4.

Solution

In Qlik QMC, go to the “Analytic connections” option and change ‘localhost’ to “127.0.0.1”.<br>
Don't forget to click “Apply”.

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-Onprem-Setups/blob/main/images/AnalyticConnection.png" alt="Analytic Connection">
</p>

After that, communication between Qlik and AnalyticeGate Reporting should be possible again.