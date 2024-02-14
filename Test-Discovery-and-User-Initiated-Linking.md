## Assumptions
- You would have provided bridge url to ABDM for callbacks.
- You would have provided credentials (clientId and clientSecret) in application.properties

## Steps to test discovery and user initiated linking
### Add Patient to Wrapper Database
Bring the application up by running: 
```
docker-compose up --build
```
It would bring mongo container as well. We need to insert a patient record in mongo collection. 
Enter into mongo container by running 
```
docker exec -it abdm-wrapper_mongodb_1 bash
```
Start mongo shell by running:
```
mongosh
```
Switch or create database:
```
use abdm_wrapper
```
Create a `patients` collection:
```
db.createCollection('patients')
```
Add an item by providing the values which you want for the patient:
```
db.patients.insert({
  "name": "patient's name",
  "gender": "M",
  "dateOfBirth": "DOB in yyyy-mm-dd",
  "patientReference": "patient's reference",
  "patientDisplay": "patient's display name",
  "careContext": [
    {
      "referenceNumber": " test visit-f9af123c-a723-45c2-b50b-617f4b1a5be0",
      "display": "Consultation on Mon Jul 31 2023 08:18:37 GMT+0530 (India Standard Time)",
      "isLinked": false
    },
    {
      "referenceNumber": "test visit-f9af123c-a823-49c2-b50b-617f4b1a5be0",
      "display": "Consultation on Mon Jul 31 2023 08:18:37 GMT+0530 (India Standard Time)",
      "isLinked": false
    }
  ],
  "patientMobile": "patient's mobile number",
  "abhaAddress": "patientAbhaAddress@sbx"
})
```
Come out of mongo shell:
```
exit
```
Come out of mongo container:
```
exit
```
### Register Facility with ABDM
Run the following to get an access token:
```
curl --location 'https://dev.abdm.gov.in/gateway/v0.5/sessions' \
--header 'Content-Type: application/json' \
--data '{
    "clientId": <client id provided>,
    "clientSecret": <client secret provided>
}'
```
Register Facility:
```
curl --location --request PUT 'https://dev.abdm.gov.in/devservice/v1/bridges/addUpdateServices' \
--header 'Authorization: Bearer <accessToken from previous curl command>' \
--header 'Content-Type: application/json' \
--data '[
    {
        "id": "Demo_Ajitesh_HIP",
        "name": "Demo Ajitesh HIP",
        "type": "HIP",
        "active": true,
        "alias": [
            "Demo_Ajitesh_HIP"
        ]
    }
]'
```
### On PHR App
- Login into the PHR app using the details which are stored in DB which is your ABHA Address.
- Search the HIP in PHR app : `Linked Facility` > Click on `(+)` -> Search for the facility (name of the registered facility)
- Select the facility from searched results and then hit `Fetch Records`.
- The wrapper responses with a set of careContexts to the PHR
- Select few / all careContexts and click `Link Records`
- For OTP if the facility sends OTP enter it, else enter a dummy otp ie: "**123456**"
- After confirmation, a message will be displayed  saying **"Successfully Linked"**.