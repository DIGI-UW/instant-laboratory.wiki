## Facility Registry Worklow 
#### Background
A Facility Registry (FR) is a vital component of a Health Information Exchange that stores, manages, and distributes information on a Master Facility List (MFL). Systems and services connected to an HIE can require the services of a FR for referrals, care transfer, continuum of care, logistics, laboratory ordering and resulting, and many other key workflow

FHIR support for FR workflows is documented as part of IHE's [mCSD Profile](https://wiki.ihe.net/index.php/Mobile_Care_Services_Discovery_(mCSD))  and [Implementation Guide](https://ihe.github.io/ITI.mCSD/index.html). The mCSD Profile specifies the interactions between Care Service Suppliers and Consumers for finding care services, updating the available care services, and maintaining a MFL. The key resources required for the mCSD use cases and workflows include Location, Organization, Practitioner, PractitionerRole, and HealthService:

<img width="668" alt="mCSD" src="https://user-images.githubusercontent.com/29783151/142468741-29ae3692-addb-411f-ba79-253fedf2336b.png">

#### Setting Up Facility Registry WorkFlows Between OpenELIS and GOFR with Instant OpenHIE 
1.  Install [Docker](https://docs.docker.com/get-docker/), [Docker Compose](https://docs.docker.com/compose/install/).  see more [Getting started with Instant OpenHIE](https://openhie.github.io/instant/docs/introduction/getting-started) 

2. Clone the repository (WIP)    
   `git clone https://github.com/I-TECH-UW/instant-laboratory.git -b LAB_FACILITY`

3. Configure the periodic interval for OpenELIS to fetch facilities from GOFR               
   ie set the [schedule.fixedRate](https://github.com/I-TECH-UW/instant-laboratory/blob/LAB_FACILITY/lab/docker/importer/volume/properties/common.properties#L25) in terms of milliseconds

4. From the Project directory ,Run                   
     `yarn`                 
     `yarn docker:build`                 
     ` yarn docker:instant init -t docker core facility lab`

 this will start the following services

| Instance          | url                              | Login Credentials              |
| -----------       | -----------                      |-----------                     |
| OpenELIS (Lab)    | https://localhost:8443           | admin : adminADMIN!            |
| GOFR (Facility)   | http://localhost:4000            | root@gofr.org  : gofr          |
| OpenHIM (IoL)     | http://localhost.org:9000        | root@openhim.org : instant101  |
  


#### Remote Test enviroment

| Instance          | url                                  | Login Credentials              |
| -----------       | -----------                          |-----------                     |
| OpenELIS (Lab)    | https://testapi.openelisci.org:8445  | admin : adminADMIN!            |
| GOFR (Facility)   | http://testapi.openelisci.org:4000   | root@gofr.org  : gofr          |
| OpenHIM (IoL)     | http://testapi.openelisci.org:9000   | root@openhim.org : instant101  |



