## Facility Registry Workflows
### Background
A Facility Registry (FR) is a vital component of a Health Information Exchange that stores, manages, and distributes information on a Master Facility List (MFL). Systems and services connected to an HIE can require the services of a FR for referrals, care transfer, continuum of care, logistics, laboratory ordering and resulting, and many other key workflow

FHIR support for FR workflows is documented as part of IHE's [mCSD Profile](https://wiki.ihe.net/index.php/Mobile_Care_Services_Discovery_(mCSD))  and [Implementation Guide](https://ihe.github.io/ITI.mCSD/index.html). The mCSD Profile specifies the interactions between Care Service Suppliers and Consumers for finding care services, updating the available care services, and maintaining a MFL. The key resources required for the mCSD use cases and workflows include Location, Organization, Practitioner, PractitionerRole, and HealthService:

<img width="668" alt="mCSD" src="https://user-images.githubusercontent.com/29783151/142468741-29ae3692-addb-411f-ba79-253fedf2336b.png">

### Working With  GOFR 
The Global Open Facility Registry ([GOFR](https://github.com/intrahealth/gofr)) is the reference OpenHIE Implementation of a [Facility Registry](https://wiki.ohie.org/display/SUB/Facility+Registry+Community) . see [official docs](https://intrahealth.github.io/gofr/) and some [videos](https://www.facilitymatch.net/documentation) on how to work with GOFR.

#### Setting Up GOFR with Instant OpenHIE
* setup the enviroment for Instant ,see [more](https://openhie.github.io/instant/docs/introduction/getting-started)
* clone the the instant repository

      git clone https://github.com/I-TECH-UW/instant-laboratory.git -b LAB_FACILITY
* Run the following from the project root directory 

      yarn     
      yarn docker:build    
      yarn docker:instant init -t docker facility 

* Acces GOFR at `http://localhost:4000 ` and you can login with `root@gofr.org : gofr   `

### Remote Test Instances

| Instance          | url                                  | Login Credentials              |
| -----------       | -----------                          |-----------                     |
| OpenELIS (Lab)    |https://35.83.181.154:8443/           | admin : adminADMIN!            |
| GOFR (Facility)   | http://35.83.181.154:4000/           | root@gofr.org  : gofr          |
| OpenHIM (IoL)     | http://35.83.181.154:9000/           | root@openhim.org : instant101  |
| OpenMRS (emr)     | http://35.83.181.154:8090/openmrs/   | admin : Admin123               |
| HapiFHir(shr)     |http://35.83.181.154:3447/            |                                 |
