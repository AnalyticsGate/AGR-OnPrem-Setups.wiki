For some customers it can happen that the analytics connection of Qlik AG does not find reporting.
This is often due to the fact that Windows prefers IPv6 instead of IPv4 since server version 2016 or higher.
If you enter the command ping localhost in a CMD, you can see whether your system speaks IPv6 or IPv4.
If you get ::1 back, you can solve the problem under QMC > Analytics connection from localhost to 127.0.0.1.
