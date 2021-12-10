### Setting Up Facility Registry WorkFlows Between OpenMRS and GOFR Through OpenHIM with Instant OpenHIE 

1.  Install [Docker](https://docs.docker.com/get-docker/), [Docker Compose](https://docs.docker.com/compose/install/).  see more [Getting started with Instant OpenHIE](https://openhie.github.io/instant/docs/introduction/getting-started) 

2. Clone the repository (WIP)    

         git clone https://github.com/I-TECH-UW/instant-laboratory.git -b LAB_FACILITY

3. We use the Facility Registry Client [Module](https://github.com/I-TECH-UW/openmrs-module-facilityregistry) to poll facilities from GOFR.
   in case new changes are made to the module ,re-compile the module again and put the omod file under the [modules](https://github.com/I-TECH-UW/instant-laboratory/tree/LAB_FACILITY/emr/docker/importer/volume/modules) folder ,to be loaded by OPenMRS on startup

4. From the Project directory ,Run 
                  
         yarn                
         yarn docker:build                 
         yarn docker:instant init -t docker core facility emr

 This will start the following services

| Instance          | url                              | Login Credentials              |
| -----------       | -----------                      |-----------                     |
| OpenMRS (emr)    | https://localhost:8090            | admin : Admin123               |
| GOFR (Facility)   | http://localhost:4000            | root@gofr.org  : gofr          |
| OpenHIM (IoL)     | http://localhost.org:9000        | root@openhim.org : instant101  |

5. The module creates A shedulable Task ` Facility Registry Task` which can be stoped or sheduled to run at a given interval
   ![image](https://user-images.githubusercontent.com/29783151/145593817-008f7cd9-d251-4f0d-a054-065a60572ade.png)

6. Configure these Global properties to the right values to point to the OpenHIM facility registry channel

| Global Property                 | value                                     | 
| -----------                     | -----------                               |
| facilityregistry.serverUrl      | http://openhim-core:5001/facility/DEFAULT | 
| facilityregistry.authUrl        | http://openhim-core:5001/auth/token       | 
| facilityregistry.userName       | root@gofr.org                             | 
| facilityregistry.password       | gofr                                      | 

 ![image](https://user-images.githubusercontent.com/29783151/145594341-2c7ba425-0828-455d-b885-7a119745340a.png)

  NOTE : In order to poll facilities loaded from a remote source in GOFR ,
   change the Global property `facilityregistry.serverUrl`  to   `http://openhim-core:5001/facility/datasource_partition `  
  see [more](https://github.com/I-TECH-UW/instant-laboratory/wiki#working-with-gofr-partitions) working with GOFR partitions
    
   

5. Add facility to GOFR , or you can pull from a remote source
   ![gofr](https://user-images.githubusercontent.com/29783151/142486359-a2b16fb1-4229-4adf-965b-ecbffd64198f.png)

6 OpenMRS will start polling facilities from GOFR through OpenHIM

![openhim](https://user-images.githubusercontent.com/29783151/142486509-8a837bbf-1c55-4612-b0b0-0c4c13810829.png)

7 Then the added facility can be accesed with in OpenMRS tagged `mCSD_Location` or `mCSD_Organization`

![image](https://user-images.githubusercontent.com/29783151/145599931-526326df-bc1e-4a37-82ff-9b41b5eb678a.png)







