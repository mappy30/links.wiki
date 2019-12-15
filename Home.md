Welcome to the links wiki!

blog to make ui5 work https://sapinsider.wispubs.com/Assets/Articles/2016/February/SPJ-OData-Service-and-SAP-Fiori-A-Step-by-Step-Tutorial

https://wiki.scn.sap.com/wiki/display/ABAP/XLSX+Upload+-+Unified+Approach

https://www.sap.com/documents/2015/07/ced1ac7f-527c-0010-82c7-eda71af511fa.html


Cloud connector: How I installed on windows 10:

Hi Ugo, Roberto, Patrick

Does SAP Hana Cloud Connector work on Windows 10 ? ===> yes, it is possible.

I installed SAP Hana Cloud Connector on Windows 10 successfully and working fine.



Resolution: window10, 64 bit machine (i used JDK 1.7)

1) Make sure JDK version 1.6/1.7 only not higher

2) Make sure environement variable for Path="C:\Program Files\Java\jdk1.7.0_79\bin" and

JAVA_Home="C:\Program Files\Java\jdk1.7.0_79"

3) Make sure during the installation jdk path is "C:\Program Files\Java\jdk1.7.0_79" (for sapcc-2.7.1-windows-x64.msi/sapcc-2.7.2-windows-x64.msi)

because JDK 1.8 is not supported for this insallation

4) Make sure open https://localhost:8443/ in chrome browser,

=>you got message as "Your connection is not secure",

=>click on Advanced button then you got message as

"localhost:8443 uses an invalid security certificate.",

i.e. The certificate is not trusted because it is self-signed. The certificate is only valid for SCC

=> click on Add Exception button and confirm security exception for "https://localhost:8443/" then

you wil get "SAP HANA Cloud Connector Login" screen


link to enter values in cloud connector: 

https://help.sap.com/viewer/6d3eac5a9e3144a7b43932a1078c7628/Cloud/en-US/f80ca2ed71a844498073ff5692b5036f.html
