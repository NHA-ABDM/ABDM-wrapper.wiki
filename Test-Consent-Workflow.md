## Assumptions
- You would have linked few care contexts from your HIP. See [here](https://github.com/NHA-ABDM/ABDM-wrapper/wiki/Test-Discovery-and-User-Initiated-Linking) on how to do that.

## Steps to test consent workflow
### Start wrapper 
```
docker-compose up --build
```
### Issuing consent-init request:
This can be done in two ways:
1.  Send a `POST` request to http://localhost:8082/v1/consent-init with the following request body:
```
{
    "requestId": "{{$guid}}",
    "timestamp": "{{$isoTimestamp}}",
    "consent": {
        "purpose": {
            "text": "string",
            "code": "CAREMGT"
        },
        "patient": {
            "id": "ajitesh6x@sbx"
        },
        "hiu": {
            "id": "Predator_HIP"
        },
        "requester": {
            "name": "Dr. Venu AJitesh",
            "identifier": {
                "type": "REGNO",
                "value": "MH1001",
                "system": "https://www.mciindia.org/"
            }
        },
        "hiTypes": [
            "OPConsultation"
        ],
        "permission": {
            "accessMode": "VIEW",
            "dateRange": {
                "from": "2021-09-25T12:52:34.925Z",
                "to": "2024-02-04T12:52:34.925Z"
            },
            "dataEraseAt": "2024-11-25T12:52:34.925Z",
            "frequency": {
                "unit": "HOUR",
                "value": 1,
                "repeats": 0
            }
        }
    }
}
```
2.  or by using Sample HIU

Make changes in [HIUController.java](https://github.com/NHA-ABDM/ABDM-wrapper/blob/master/sample-hiu/src/main/java/nha/abdm/hiu/HIUController.java): Create request body in `initiateConsent` method.

Start Sample HIU
```
cd sample-hiu
```
```
gradle bootRun
```
Start Postman and hit http://localhost:8083/v1/test-wrapper/consent-init
This in turn will call respective wrapper api to start consent workflow.


### Checking consent request status:
1. If you have chosen the first method above to create consent then you will get client_request_id in the response. Use that request id to issue a `GET` request from postman to http://localhost:8082/v1/consent-status/{client-request-id}. You will get the status of the consent request.

2. If you have chosen the second method to create consent then just hit http://localhost:8083/v1/test-wrapper/consent-status. This in turn will call wrapper's respective api and you will get the status of consent request.

### Granting consent on PHR
- Post consent-init call, you will get a notification on your PHR app.
- Select the HIP and care contexts for which you want to grant consent.
- Hit Grant Consent

Upon granting consent, gateway notifies HIU and HIP (wrappers) and both of them save the consent artefact. 
