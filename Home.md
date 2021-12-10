## Facility Registry Worklow 
### Background
A Facility Registry (FR) is a vital component of a Health Information Exchange that stores, manages, and distributes information on a Master Facility List (MFL). Systems and services connected to an HIE can require the services of a FR for referrals, care transfer, continuum of care, logistics, laboratory ordering and resulting, and many other key workflow

FHIR support for FR workflows is documented as part of IHE's [mCSD Profile](https://wiki.ihe.net/index.php/Mobile_Care_Services_Discovery_(mCSD))  and [Implementation Guide](https://ihe.github.io/ITI.mCSD/index.html). The mCSD Profile specifies the interactions between Care Service Suppliers and Consumers for finding care services, updating the available care services, and maintaining a MFL. The key resources required for the mCSD use cases and workflows include Location, Organization, Practitioner, PractitionerRole, and HealthService:

<img width="668" alt="mCSD" src="https://user-images.githubusercontent.com/29783151/142468741-29ae3692-addb-411f-ba79-253fedf2336b.png">

### Setting Up Facility Registry WorkFlows Between OpenELIS and GOFR Through OpenHIM with Instant OpenHIE 
1.  Install [Docker](https://docs.docker.com/get-docker/), [Docker Compose](https://docs.docker.com/compose/install/).  see more [Getting started with Instant OpenHIE](https://openhie.github.io/instant/docs/introduction/getting-started) 

2. Clone the repository (WIP)    

         git clone https://github.com/I-TECH-UW/instant-laboratory.git -b LAB_FACILITY

3. Configure the periodic interval for OpenELIS to fetch facilities from GOFR               
   ie set the [schedule.fixedRate](https://github.com/I-TECH-UW/instant-laboratory/blob/LAB_FACILITY/lab/docker/importer/volume/properties/common.properties#L25) in milliseconds

4. From the Project directory ,Run 
                  
         yarn                
         yarn docker:build                 
         yarn docker:instant init -t docker core facility lab

 This will start the following services

| Instance          | url                              | Login Credentials              |
| -----------       | -----------                      |-----------                     |
| OpenELIS (Lab)    | https://localhost:8443           | admin : adminADMIN!            |
| GOFR (Facility)   | http://localhost:4000            | root@gofr.org  : gofr          |
| OpenHIM (IoL)     | http://localhost.org:9000        | root@openhim.org : instant101  |

5. Add facility to GOFR , or you can pull from a remote source
   ![gofr](https://user-images.githubusercontent.com/29783151/142486359-a2b16fb1-4229-4adf-965b-ecbffd64198f.png)

6 OpenELIS will start polling facilities from GOFR through OpenHIM

![openhim](https://user-images.githubusercontent.com/29783151/142486509-8a837bbf-1c55-4612-b0b0-0c4c13810829.png)

7 Then the added facility can be accesed with in OpenELIS

![openelis](https://user-images.githubusercontent.com/29783151/142486699-ee25987d-bb0c-41bc-9d60-d25fcbf16d4a.png)


### Setting Up Facility Registry WorkFlows Between OpenMRS and GOFR Through OpenHIM with Instant OpenHIE 
  
### Remote Test enviroment

| Instance          | url                                  | Login Credentials              |
| -----------       | -----------                          |-----------                     |
| OpenELIS (Lab)    |https://35.83.181.154:8443/           | admin : adminADMIN!            |
| GOFR (Facility)   | http://35.83.181.154:4000/           | root@gofr.org  : gofr          |
| OpenHIM (IoL)     | http://35.83.181.154:9000/           | root@openhim.org : instant101  |
| OpenMRS (emr)     | http://35.83.181.154:8090/openmrs/   | admin : Admin123               |
| HapiFHir(shr)     |http://35.83.181.154:3447/            |                                 |


