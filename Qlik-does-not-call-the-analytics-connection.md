For some customers, the Qlik Sense analytical connection may not be able to connect to AG Reporting.<br>
There are often several reasons for this.

1. IPv6 and IPv4 are only partially configured.<br>
From Windows 10 and Windows Server 2016 or higher, IPv6 is preferred by the operating system instead of IPv4.<br>
Unless something else has been explicitly configured here.

2. The DNS server does not return the correct answer or no answer.<br>
Use the following commands to check whether everything is set correctly.

Check whether AG Reporting is listening to Qlik.

`netstat -ano | findstr "40263"`

_correct result:_<br>
  TCP    127.0.0.1:40263        0.0.0.0:0              ABHÖREN         18736<br>
  TCP    127.0.0.1:40263        127.0.0.1:55912        HERGESTELLT     18736<br>
  TCP    127.0.0.1:55912        127.0.0.1:40263        HERGESTELLT     18736<br>
  TCP    [::1]:40263            [::]:0                 ABHÖREN         18736

Check whether "localhost" is resolved correctly.

`nslookup localhost`

_correct result:_<br>
Name:    localhost <br>
Addresses:  ::1 <br>
          127.0.0.1

If nothing helps, enter 127.0.0.1 directly under Hosts.

<p align=center>
  <img src="https://github.com/AnalyticsGate/AGR-Onprem-Setups/blob/main/images/AnalyticConnection.png" alt="Analytic Connection">
</p>
