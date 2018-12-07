![](https://sudonum.com/img/logo.png)

                           Liquid SMSC Down (Neotel SIP Trunk Down!

***Overview***

All SMS traffic inbound & outbound runs through smppir1.sudonum.com.  The SMSC we run is Jasmin SMS.  It is an open source SMS gateway.  For MT (Mobile Terminated) SMS we use Liquid/ Neotel but have a backup route through BulkSMS.

Jasmin is configured via Telnet. Basics: TAB TAB to show commands. `ok` to submit a change `ko` to cancel a change.

***Procedure***

1.) Log into smppir1.sudonum.com <br>
2.) Change Default SMS MT route <br>

![](file:///home/oem/image1.png)

a.) telnet 127.0.0.1 8990 <br>
b.) Username: jcliadmin / Password: jclipwd <br>
c.) Check status of the binds: `smpccm -l` <br>

![](/home/oem/Downloads/Liquid SMSC Down (Neotel SIP Trunk Down!)/images/image1.png)



