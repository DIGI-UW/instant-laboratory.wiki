## Background
A Facility Registry (FR) is a vital component of a Health Information Exchange that stores, manages, and distributes information on a Master Facility List (MFL). Systems and services connected to an HIE can require the services of a FR for referrals, care transfer, continuum of care, logistics, laboratory ordering and resulting, and many other key workflow

FHIR support for FR workflows is documented as part of IHE's [mCSD Profile](https://wiki.ihe.net/index.php/Mobile_Care_Services_Discovery_(mCSD))  and [Implementation Guide](https://ihe.github.io/ITI.mCSD/index.html). The mCSD Profile specifies the interactions between Care Service Suppliers and Consumers for finding care services, updating the available care services, and maintaining a MFL. The key resources required for the mCSD use cases and workflows include Location, Organization, Practitioner, PractitionerRole, and HealthService:

<img width="668" alt="mCSD" src="https://user-images.githubusercontent.com/29783151/142468741-29ae3692-addb-411f-ba79-253fedf2336b.png">

## Working With  GOFR 
The Global Open Facility Registry ([GOFR](https://github.com/intrahealth/gofr)) is the reference OpenHIE Implementation of a [Facility Registry](https://wiki.ohie.org/display/SUB/Facility+Registry+Community) . see [official docs](https://intrahealth.github.io/gofr/) and some [videos](https://www.facilitymatch.net/documentation) on how to work with GOFR.

### Setting Up GOFR with Instant OpenHIE
* setup the enviroment for Instant ,see [more](https://openhie.github.io/instant/docs/introduction/getting-started)
* clone the instant repository (WIP)

      git clone https://github.com/I-TECH-UW/instant-laboratory.git
* Run the following from the project root directory 

```sh
yarn    
yarn docker:build    
yarn docker:instant init -t docker facility lab emr
```

* Access GOFR at `http://localhost:4000 ` and you can login with `root@gofr.org : gofr   `

### Making API calls to GOFR 
GOFR is built on top of [HAPI-FHIR](https://github.com/hapifhir/hapi-fhir-jpaserver-starter) server ,therefore it supports all FHIR operations supported by the HAPI-FHIR server.

* API Authentication with GOFR    
GOFR uses  Bearer Token Authentication to authenticate API calls.
you first need to obtain token by making a POST request to `http://localhost:4000/auth/token` with `username` and `password` as POST body. This returns the access_token that you can use to access GOFR
ie 

       curl -XPOST -H 'Content-Type: application/json' -d '{"username":"root@gofr.org", "password": "gofr"}' http://localhost:4000/auth/token'

* Then you can make API calls with the above token as the Bearer Authentication Token

        GET : http://localhost:4000/fhir/DEFAULT/Locations

### Working with GOFR Partitions
* By default , GOFR is set to work with [HAPI-FHIR Partitions](https://hapifhir.io/hapi-fhir/docs/server_jpa_partitioning/partitioning.html#:~:text=HAPI%20FHIR%205.0.,a%20set%20of%20resources%20together.) and by default the **DEFAULT** Partition is created in the HAPI-FHIR server 

* By default Facilities added via the GUI are added to the **DEFAULT** partition .
 ie to query or create Facilities added via the GUI ,use the default Partition ie  `http://localhost:4000/fhir/DEFAULT/Location`

* When a new Datasource is Created , GOFR creates a new partion with a name corresponding to the Data Source Name. The Datasource id (Random UUID) is appended to to the Datasource Name to create the Partition name. ie for the Datsource named **openmrs** , a partiiton named
 eg `openmrse9b41c35-7c85-46df-aeea-a4e8dbf0364e` will be created. For now ,you can know the partion name created from the Logs.

* To query facilities Loaded from a datsource , use the specific datasource Partion ie `http://localhost:4000/fhir/PARTITION_NAME/Location` eg `http://localhost:4000/fhir/openmrse9b41c35-7c85-46df-aeea-a4e8dbf0364e/Location`
    
See more details about [GOFR Partitions](https://intrahealth.github.io/gofr/user_guide/partitions/)
### Remote Test Instances

| Instance          | url                                  | Login Credentials              |
| -----------       | -----------                          |-----------                     |
| OpenELIS (Lab)    |https://instant.openelis-global.org:8443/           | admin : adminADMIN!            |
| GOFR (Facility)   | http://instant.openelis-global.org:4000/           | root@gofr.org  : gofr          |
| OpenHIM (IoL)     | http://instant.openelis-global.org:9000/           | root@openhim.org : instant101  |
| OpenMRS (emr)     | http://instant.openelis-global.org:8090/openmrs/   | admin : Admin123               |
| HAPI-FHIR(shr)     |http://instant.openelis-global.org:3447/            |                                 |
