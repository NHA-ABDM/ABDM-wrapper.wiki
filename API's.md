# Common
## Add Patient into the wrapper
``` Bash 
curl --location --request PUT 'localhost:8082/v1/add-patients' \
--header 'Content-Type: application/json' \
--data-raw '[{
    "name":"Govada Venu Ajitesh",
    "abhaAddress":"govada2704@sbx",
    "patientReference":"govada2704",
    "gender":"M",
    "dateOfBirth":"YYYY-MM-DD",
    "display": "Govada Venu Ajitesh",
    "patientMobile":"Patient mobile"
    }
]
'
```

***

***


# HIP
### HIP Initiated Linking API
``` Bash 
curl --location 'localhost:8082/v1/link-carecontexts' \
   --header 'Content-Type: application/json' \
   --data-raw '{
    "requestId": "3773b790-0d5f-4063-a94b-42f07affab86",
    "requesterId":"Predator_HIP",
    "abhaAddress":"ajiteshx@sbx",
    "authMode":"DEMOGRAPHICS",
	"patient": {
            "careContexts": [
                {
                    "referenceNumber": "visit-ajitesh-3-29/02/2024",
                    "display": "ajitesh OP-3-on 29/02/2024"
                }
            ]
	}
}
'
```
* "authMode":"DEMOGRAPHICS","MOBILE_OTP"

***

### verify-otp API if authmode="MOBILE_OTP"
``` Bash 
curl --location 'localhost:8082/v1/verify-otp' \
--header 'Content-Type: application/json' \
--data '{
    "loginHint": "hipLinking",
    "requestId":"3fec25a3-5e2a-45c0-ac74-3f16e94d7654", 
    "authCode":"570251" 
}
'
```
### Status of HIP Linking API
``` Bash 
curl --location 'localhost:8082/v1/link-status/c0295399-dd27-4172-aff2-2f8e441bc0d4'
```

### Expose API to send FHIR to Wrapper when a request comes to Facility with end-point
``` Bash
/health-information
{
    "careContextsWithPatientReferences":[
        {
            "patientReference":"",
            "careContextReference":""
        }
    ]
}
```
* return with "bundleContent":"FHIR data"

***


***
# HIU
### Consent Init API
``` Bash 
curl --location 'localhost:8082/v1/consent-init' \
--header 'Content-Type: application/json' \
--data-raw '{
    "requestId": "71abf992-7005-436c-a231-e42e5cd21d19",
    "timestamp": "2024-03-01T21:20:08.701Z",
    "consent": {
        "purpose": {
            "text": "string",
            "code": "CAREMGT"
        },
        "patient": {
            "id": "ajiteshx@sbx"
        },
        "hiu": {
            "id": "Predator_HIP"
        },
        "requester": {
            "name": "Dr. Venu AJitesh",
            "identifier": {
                "type": "REGNO",
                "value": "MH1001",
                "system": "https://www.mciindia.org"
            }
        },
        "hiTypes": [
            "OPConsultation"
        ],
        "permission": {
            "accessMode": "VIEW",
            "dateRange": {
                "from": "2023-02-16T11:43:18.548Z",
                "to": "2024-02-15T11:43:18.548Z"
            },
            "dataEraseAt": "2024-10-16T11:43:18.548Z",
            "frequency": {
                "unit": "HOUR",
                "value": 1,
                "repeats": 0
            }
        }
    }
}'
```
### Status of consents API
``` Bash 
curl --location 'localhost:8082/v1/consent-status/2ca7b379-9493-408a-b242-5fb55aad8e59'
```
### Request for the Records API
``` Bash 
curl --location 'localhost:8082/v1/health-information/fetch-records' \
--header 'Content-Type: application/json' \
--data '{
    "requestId":"b1427c20-74f8-49b9-becd-7c8790b7860f",
    "consentId":"3a7c740e-2fbb-4a8b-8297-30d0bc12c57c"
}'
```
### Get the status along with FHIR bundles API
``` Bash
curl --location 'localhost:8082/v1/health-information/status/0c2d3bc8-7488-46c3-8df6-68bab43bbb8a'
```