This utility allows you to download the report and disk files of GoldenGate deployments from the connection to a Service Manager.
It works with GoldenGate Microservices Deployments in insecure mode.

Prerequisites:
- JDK 1.8 minimum
- Have a properties file in the jar launch directory. Example oggConnect.properties

      oggUrl=http:// ip adress or alias hostname:service manager port
      defaultDir=output directory

  Example: 

      oggUrl=http://localhost:7000
      defaultDir=/u01/goldengate/reports

 
This file contains 2 parameters:
- The connection chain to the GoldenGate service manager
- The output directory for receiving report and discard files


     It is possible to have several properties files in the installation directory with different names. The name of the properties file is part of the utility's startup parameters.


Launching the utility: 2 possible methods


1 - With the user parameters, GoldenGate password of the Service Manager and properties file as parameters:


     java -jar getOggReport.jar userOgg passwordOgg oggConnect.properties

![image](https://github.com/StephaneBraun/Retrieve-GoldenGate-Report-API-non-secure-/assets/119328984/e4e658af-7874-4e70-989b-40d2def7ed57)


2 - With prompt command for the user, GoldenGate password from the Service Manager and properties file:

     java -jar getOggReport.jar

![image](https://github.com/StephaneBraun/Retrieve-GoldenGate-Report-API-non-secure-/assets/119328984/d1b9aaad-faf9-4aaf-96bc-786eb5795646)


The utility will automatically create under the directory declared via the defaultDir variable a subdirectory OGG_REPORT_yyyy_mm_dd_hh_mi_ss, and subdirectories corresponding to the name of the GoldenGate deployment

![image](https://github.com/StephaneBraun/Retrieve-GoldenGate-Report-API-non-secure-/assets/119328984/521d742b-20f0-4076-9b49-7cb3645fa6f9)



