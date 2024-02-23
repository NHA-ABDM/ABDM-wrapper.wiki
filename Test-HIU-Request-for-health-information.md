## Assumptions
- The user from PHR application has granted the consent.
- After the consent grant, using the get /consent-status API, fetch the consentId.

## Steps to test health-information request workflow
### Start wrapper 
```
docker-compose up --build
```
### Issuing health-information request
Send a `POST` request to localhost:8082/v1/health-information/fetch-records with the following request body:
```
{
    "requestId":"{{$guid}}",
    "consentId":"372d0ddd-67f2-4388-a84a-04a19420bb7b"
}

```
### Checking the status of health-information request
Send a `GET` request to localhost:8082/v1/health-information/status/{clientRequestId}
- clientRequestId is the requestId in health-information.
- The response of this GET request has FHIR bundles sent by HIP, or else NULL.

