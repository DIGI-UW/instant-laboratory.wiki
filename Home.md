## Facility Registry Worklow 
#### Background
A Facility Registry (FR) is a vital component of a Health Information Exchange that stores, manages, and distributes information on a Master Facility List (MFL). Systems and services connected to an HIE can require the services of a FR for referrals, care transfer, continuum of care, logistics, laboratory ordering and resulting, and many other key workflow

FHIR support for FR workflows is documented as part of IHE's [mCSD Profile](https://wiki.ihe.net/index.php/Mobile_Care_Services_Discovery_(mCSD))  and [Implementation Guide](https://ihe.github.io/ITI.mCSD/index.html). The mCSD Profile specifies the interactions between Care Service Suppliers and Consumers for finding care services, updating the available care services, and maintaining a MFL. The key resources required for the mCSD use cases and workflows include Location, Organization, Practitioner, PractitionerRole, and HealthService:

<img width="668" alt="mCSD" src="https://user-images.githubusercontent.com/29783151/142468741-29ae3692-addb-411f-ba79-253fedf2336b.png">


#### Test Servers

| Instance          | url                                  | Login Credentials              |
| -----------       | -----------                          |-----------                     |
| OpenElis (Lab)    | https://testapi.openelisci.org:8445  | admin : adminADMIN!            |
| GOFR (Facility)   | http://testapi.openelisci.org:4000   | root@gofr.org  : gofr          |
| OpenHIM (IoL)     | http://testapi.openelisci.org:9000   | root@openhim.org : instant101  |

#### Setting Up Facility Registry WorkFlows Between OpenELIS and GOFR with Instant OpenHIE 

