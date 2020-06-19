
<h1>
Welcome to the rms-ui wiki!
</h1>

```
Instructions for booting the RMS-UI using Git Bash:
   git clone <this repository>
   cd rms-ui
   To start:
      npm start
   To build:
      npm run build

To login, we currently use the auth-service microservice. To allow the API to recognize the 
auth-service, you will need to boot:
   config-service
   discovery-service
   gatway-service
   auth-service
using mvn spring-boot:run.

To populate tables relating to campuses, buildings, and rooms, you will need to boot:
   campus-service
using mvn spring-boot:run.

To populate tables relating to employees, you will need to boot 
   employee-service
using mvn spring-boot:run

Currently, search service is not integrated with the UI. 
```

**Created: 6/19/2020**
**Updated 6/19/2020 (6 days before Batch 2's showcase)**
