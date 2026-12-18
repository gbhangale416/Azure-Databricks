# **Self-hosted Microsoft FHIR Server R4 – API Reference and Postman Examples**

Your FHIR Server is now processing Patient creation requests and storing resources in Azure SQL Database.

Below is a practical FHIR R4 API collection you can use to test your deployment, create patients, manage clinical records, search resources, and retrieve patient information.

## **1. Configure your FHIR API**

Your FHIR base URL:

```
https://<YOUR-APP-NAME>.azurewebsites.net
```

For example, using your deployed App Service hostname:

```
https://<Hostname>.azurewebsites.net
```

**Postman configuration**

| Setting              | Value                   |
| -------------------- | ----------------------- |
| Base URL             | Your App Service URL    |
| FHIR version         | R4                      |
| API format           | JSON                    |
| Content-Type         | `application/fhir+json` |
| Accept               | `application/fhir+json` |
| Authentication       | No Auth                 |
| Authorization header | Not required            |

FHIR authentication disabled

In Postman:

1. Create a new Collection named `Self-Hosted FHIR R4`.
2. Select the collection's Authorization tab.
3. Set Type to **No Auth**.
4. Add the headers:

```
Accept: application/fhir+json
Content-Type: application/fhir+json
```

## **2. FHIR API operations**

FHIR uses REST API interactions for creating, reading, updating, deleting, and searching resources.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://hl7.org\&sz=32)

FHIR v4.0.1+1



| Operation            | HTTP method | Endpoint                              |
| -------------------- | ----------- | ------------------------------------- |
| Capability Statement | GET         | `/metadata`                           |
| Create resource      | POST        | `/{ResourceType}`                     |
| Read resource        | GET         | `/{ResourceType}/{id}`                |
| Update resource      | PUT         | `/{ResourceType}/{id}`                |
| Delete resource      | DELETE      | `/{ResourceType}/{id}`                |
| Search resource      | GET         | `/{ResourceType}?parameters`          |
| Resource history     | GET         | `/{ResourceType}/{id}/_history`       |
| Resource version     | GET         | `/{ResourceType}/{id}/_history/{vid}` |
| System history       | GET         | `/_history`                           |
| Transaction          | POST        | `/`                                   |
| Batch                | POST        | `/`                                   |

These are standard R4 interactions; actual support should be checked in your server's CapabilityStatement.

## **3. Patient APIs**

[What is FHIR? A Beginner's Guide - Medblocks Blog](https://images.openai.com/static-rsc-4/ZpJL3khDRYl1lD42HiMefGQnduSy0HXHmf4HuCFoWXpd0iMZRzfQDYFsKphe-bU-d8aJFGWmTU_TVjL-9g2PsLhkdtw5oIYhOBZwziFXk6U5viewkIbKR26OpeQYO9Bl-LA4ao4Gz9tdbemJfAqF-Pr-RgcnsNEI9w9cW1eePAM?purpose=inline)

[medblocks.com](https://medblocks.com/blog/what-is-fhir?utm_source=chatgpt.com)

### **API 1 – Get FHIR Capability Statement**

**Purpose:** Check the FHIR version and server-supported capabilities.

GET

`{{FHIR_BASE_URL}}/metadata`

Expected response: `200 OK`

Look for:

```
{
  "resourceType": "CapabilityStatement",
  "fhirVersion": "4.0.1",
  "status": "active"
}
```

The actual response contains additional information about supported resources and operations.

### **API 2 – Create Patient**

POST

`{{FHIR_BASE_URL}}/Patient`

Request body:

```
{
  "resourceType": "Patient",
  "active": true,
  "identifier": [
    {
      "system": "https://hospital.example.org/mrn",
      "value": "MRN10001"
    }
  ],
  "name": [
    {
      "use": "official",
      "family": "Sharma",
      "given": ["Rahul"]
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15",
  "telecom": [
    {
      "system": "phone",
      "value": "+919876543210",
      "use": "mobile"
    }
  ],
  "address": [
    {
      "use": "home",
      "city": "Pune",
      "state": "Maharashtra",
      "country": "India"
    }
  ]
}
```

Expected response:

```
201 Created
```

The response contains a server-generated resource ID.

Example:

```
{
  "resourceType": "Patient",
  "id": "12345",
  "meta": {
    "versionId": "1"
  }
}
```

Save the returned ID for subsequent requests.

### **API 3 – Get Patient by ID**

GET

`{{FHIR_BASE_URL}}/Patient/12345`

Expected response: `200 OK`

Returns the complete Patient resource.

### **API 4 – Search All Patients**

GET

`{{FHIR_BASE_URL}}/Patient`

Returns a Bundle containing matching Patient resources.

### **API 5 – Search Patient by Name**

GET

`{{FHIR_BASE_URL}}/Patient?name=Rahul`

### **API 6 – Search Patient by Identifier**

GET

`{{FHIR_BASE_URL}}/Patient?identifier=https://hospital.example.org/mrn|MRN10001`

For this request, URL-encode the `|` character as `%7C` if required by your HTTP client.

### **API 7 – Update Patient**

PUT

`{{FHIR_BASE_URL}}/Patient/12345`

Request body:

```
{
  "resourceType": "Patient",
  "id": "12345",
  "active": true,
  "name": [
    {
      "use": "official",
      "family": "Sharma",
      "given": ["Rahul Kumar"]
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15"
}
```

Expected response: Usually `200 OK` with the updated resource.

Important: PUT replaces the resource representation. Include the fields you want to retain.

### **API 8 – Delete Patient**

DELETE

`{{FHIR_BASE_URL}}/Patient/12345`

Expected response: Usually `200 OK` or `204 No Content`, depending on the server implementation.

FHIR deletion is normally a logical deletion; historical versions may remain available.

## **4. Observation APIs – Laboratory Results and Vital Signs**

[HealthKit and Health Connect FHIR Integration](https://images.openai.com/static-rsc-4/nVpCHNvP9R2yhDacvu9M1eKX3daveorpaHYZSzq8GOgbdUMgNe-GG46GtSIN9Qv2q8rDJTEgn7kg7H--1JiCV_Tr_0SlGZk6OQWZg07eLiwWYNpJFs4Pf-3BhfZUPM7Yu0gbxzZTfeIsOOHLR7NlUfZkmhewk6TmEcgU78H7ZnY?purpose=inline)

[nirmitee.io](https://nirmitee.io/blog/apple-healthkit-google-health-connect-wearable-data-fhir-server/?utm_source=chatgpt.com)

Observation is used for clinical measurements, laboratory results, blood pressure, heart rate, body weight, and other clinical findings.

### **API 9 – Create Observation (Body Weight)**

POST

`{{FHIR_BASE_URL}}/Observation`

Request body:

```
{
  "resourceType": "Observation",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/observation-category",
          "code": "vital-signs",
          "display": "Vital Signs"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "29463-7",
        "display": "Body weight"
      }
    ]
  },
  "subject": {
    "reference": "Patient/12345"
  },
  "effectiveDateTime": "2026-12-18T10:00:00Z",
  "valueQuantity": {
    "value": 72.5,
    "unit": "kg",
    "system": "http://unitsofmeasure.org",
    "code": "kg"
  }
}
```

Expected: `201 Created`.

### **API 10 – Create Blood Pressure Observation**

POST

`{{FHIR_BASE_URL}}/Observation`

Request body:

```
{
  "resourceType": "Observation",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/observation-category",
          "code": "vital-signs"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "85354-9",
        "display": "Blood pressure panel"
      }
    ]
  },
  "subject": {
    "reference": "Patient/12345"
  },
  "component": [
    {
      "code": {
        "coding": [
          {
            "system": "http://loinc.org",
            "code": "8480-6",
            "display": "Systolic blood pressure"
          }
        ]
      },
      "valueQuantity": {
        "value": 120,
        "unit": "mmHg",
        "system": "http://unitsofmeasure.org",
        "code": "mm[Hg]"
      }
    },
    {
      "code": {
        "coding": [
          {
            "system": "http://loinc.org",
            "code": "8462-4",
            "display": "Diastolic blood pressure"
          }
        ]
      },
      "valueQuantity": {
        "value": 80,
        "unit": "mmHg",
        "system": "http://unitsofmeasure.org",
        "code": "mm[Hg]"
      }
    }
  ]
}
```

### **API 11 – Search Observations for a Patient**

GET

`{{FHIR_BASE_URL}}/Observation?patient=12345`

Search by observation category:

```
GET /Observation?patient=12345&category=vital-signs
```

Search by LOINC code:

```
GET /Observation?patient=12345&code=29463-7
```

## **5. Encounter APIs – Patient Visits**

[Endringer i helsetjenesten har gjort rollen som pasient mer krevende](https://images.openai.com/static-rsc-4/VHY_VQrX6stqbgAZ_Go6TXonVl2j2GtFQparmf0M_T3ECTsVedRzPIfl8uqwgEQDRObjc8ZSDqSchIOTTIY_qBtYSzlhmfirRemxbDH-YovLLQshPG4GcjgPdakr_5PcfKFelTrU8t_Sh0q7SQ8se31F8cBXQ4cKUIu8aRXowXk?purpose=inline)

[forskersonen.no](https://www.forskersonen.no/debattinnlegg-helse-lege/endringer-i-helsetjenesten-har-gjort-rollen-som-pasient-mer-krevende/2624086?utm_source=chatgpt.com)

Encounter represents a patient visit, consultation, admission, or other healthcare interaction.

### **API 12 – Create Encounter**

POST

`{{FHIR_BASE_URL}}/Encounter`

```
{
  "resourceType": "Encounter",
  "status": "finished",
  "class": {
    "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
    "code": "AMB",
    "display": "ambulatory"
  },
  "subject": {
    "reference": "Patient/12345"
  },
  "period": {
    "start": "2026-12-18T09:00:00Z",
    "end": "2026-12-18T09:30:00Z"
  },
  "reasonCode": [
    {
      "text": "Routine consultation"
    }
  ]
}
```

### **API 13 – Search Encounters**

```
GET /Encounter?patient=12345
```

## **6. Condition APIs – Diagnoses**

### **API 14 – Create Condition**

POST

`{{FHIR_BASE_URL}}/Condition`

```
{
  "resourceType": "Condition",
  "clinicalStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-clinical",
        "code": "active"
      }
    ]
  },
  "verificationStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status",
        "code": "confirmed"
      }
    ]
  },
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/condition-category",
          "code": "encounter-diagnosis"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://snomed.info/sct",
        "code": "44054006",
        "display": "Type 2 diabetes mellitus"
      }
    ]
  },
  "subject": {
    "reference": "Patient/12345"
  },
  "recordedDate": "2026-12-18"
}
```

### **API 15 – Search Conditions**

```
GET /Condition?patient=12345
```

## **7. Medication APIs**

FHIR supports several medication-related resources.

| Resource                 | Purpose                            |
| ------------------------ | ---------------------------------- |
| Medication               | Medication definition              |
| MedicationRequest        | Prescription/order                 |
| MedicationStatement      | Medication reported as being taken |
| MedicationAdministration | Medication administered to patient |
| MedicationDispense       | Medication supplied by pharmacy    |

### **API 16 – Create MedicationRequest**

POST

`{{FHIR_BASE_URL}}/MedicationRequest`

```
{
  "resourceType": "MedicationRequest",
  "status": "active",
  "intent": "order",
  "medicationCodeableConcept": {
    "text": "Paracetamol 500 mg"
  },
  "subject": {
    "reference": "Patient/12345"
  },
  "authoredOn": "2026-12-18",
  "dosageInstruction": [
    {
      "text": "Take one tablet twice daily"
    }
  ]
}
```

Expected: `201 Created`.

This is an illustrative prescription resource, not a clinical prescribing recommendation.

## **8. DiagnosticReport APIs**

### **API 17 – Create DiagnosticReport**

POST

`{{FHIR_BASE_URL}}/DiagnosticReport`

```
{
  "resourceType": "DiagnosticReport",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v2-0074",
          "code": "LAB"
        }
      ]
    }
  ],
  "code": {
    "text": "Complete Blood Count"
  },
  "subject": {
    "reference": "Patient/12345"
  },
  "effectiveDateTime": "2026-12-18",
  "conclusion": "Laboratory results reviewed."
}
```

## **9. AllergyIntolerance APIs**

### **API 18 – Create Allergy**

POST

`{{FHIR_BASE_URL}}/AllergyIntolerance`

```
{
  "resourceType": "AllergyIntolerance",
  "clinicalStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/allergyintolerance-clinical",
        "code": "active"
      }
    ]
  },
  "patient": {
    "reference": "Patient/12345"
  },
  "code": {
    "text": "Peanut allergy"
  },
  "reaction": [
    {
      "manifestation": [
        {
          "text": "Urticaria"
        }
      ]
    }
  ]
}
```

## **10. Other commonly used FHIR R4 resources**

| Resource            | Example use                       |
| ------------------- | --------------------------------- |
| `Practitioner`      | Doctor details                    |
| `PractitionerRole`  | Doctor's role and organization    |
| `Organization`      | Hospital details                  |
| `Location`          | Hospital department or room       |
| `Procedure`         | Surgery or clinical procedure     |
| `Immunization`      | Vaccination records               |
| `CarePlan`          | Patient care plan                 |
| `CareTeam`          | Healthcare team                   |
| `DocumentReference` | Clinical document reference       |
| `Binary`            | Actual document or file content   |
| `DiagnosticReport`  | Laboratory and diagnostic reports |
| `ServiceRequest`    | Laboratory or imaging order       |
| `ImagingStudy`      | Imaging study details             |
| `Composition`       | Clinical document structure       |

## **11. FHIR Search API examples**

FHIR supports search using query parameters. The response is generally a `Bundle` with `type: searchset`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://hl7.org\&sz=32)

FHIR v4.0.1+1



| Requirement           | API                                           |
| --------------------- | --------------------------------------------- |
| All patients          | `GET /Patient`                                |
| Patient by name       | `GET /Patient?name=Rahul`                     |
| Patient by gender     | `GET /Patient?gender=male`                    |
| Patient by birth date | `GET /Patient?birthdate=1990-05-15`           |
| Patient by identifier | `GET /Patient?identifier=MRN10001`            |
| Patient observations  | `GET /Observation?patient=12345`              |
| Blood pressure        | `GET /Observation?patient=12345&code=85354-9` |
| Patient conditions    | `GET /Condition?patient=12345`                |
| Patient encounters    | `GET /Encounter?patient=12345`                |
| Patient medications   | `GET /MedicationRequest?patient=12345`        |
| Patient allergies     | `GET /AllergyIntolerance?patient=12345`       |

### **Pagination**

To retrieve a limited number of records:

```
GET /Patient?_count=10
```

Use the `next` link returned in the search Bundle to retrieve the next page.

### **Search across resource types**

```
GET /?name=Rahul
```

This is a system-level search. Its availability depends on the server's supported capabilities.

## **12. FHIR History APIs**

FHIR maintains resource version history.

**Get Patient history**

```
GET /Patient/12345/_history
```

**Get a specific version**

```
GET /Patient/12345/_history/1
```

**Get all Patient history**

```
GET /Patient/_history
```

**Get system history**

```
GET /_history
```

## **13. Batch and Transaction APIs**

You can create multiple FHIR resources in a single HTTP request.

The important difference:

- Batch: Each operation is processed independently.
- Transaction: All operations succeed together or fail together.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://hl7.org\&sz=32)

  FHIR v4.0.1+1



### **API 19 – Create Patient and Observation in one transaction**

POST

`{{FHIR_BASE_URL}}/`

Request:

```
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "resource": {
        "resourceType": "Patient",
        "id": "patient-100",
        "active": true,
        "name": [
          {
            "family": "Patil",
            "given": ["Amit"]
          }
        ],
        "gender": "male"
      },
      "request": {
        "method": "PUT",
        "url": "Patient/patient-100"
      }
    },
    {
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "code": {
          "text": "Body weight"
        },
        "subject": {
          "reference": "Patient/patient-100"
        },
        "valueQuantity": {
          "value": 70,
          "unit": "kg"
        }
      },
      "request": {
        "method": "POST",
        "url": "Observation"
      }
    }
  ]
}
```

Expected response: `200 OK` with a transaction-response Bundle, if transaction support is enabled.

Note that the Patient is assigned a client-selected ID in this example.

## **14. Postman collection variables**

I recommend creating these variables in your Postman collection.

| Variable         | Example                              |
| ---------------- | ------------------------------------ |
| `FHIR_BASE_URL`  | `https://your-app.azurewebsites.net` |
| `PATIENT_ID`     | `12345`                              |
| `OBSERVATION_ID` | `67890`                              |
| `ENCOUNTER_ID`   | `11111`                              |

Use the following URL format:

```
{{FHIR_BASE_URL}}/Patient/{{PATIENT_ID}}
```

### **Automatically save Patient ID after creation**

In Postman, open the Create Patient request → Scripts → Post-response:

```
if (pm.response.code === 201) {
    const response = pm.response.json();

    pm.collectionVariables.set(
        "PATIENT_ID",
        response.id
    );

    console.log("Patient ID:", response.id);
}
```

Now subsequent API requests can use the saved Patient ID.

## **15. Expected HTTP status codes**

| HTTP status | Meaning                                    |
| ----------- | ------------------------------------------ |
| 200         | Request successful                         |
| 201         | Resource created                           |
| 202         | Accepted                                   |
| 204         | Successful operation without response body |
| 400         | Invalid FHIR resource or request           |
| 401         | Authentication required                    |
| 403         | Access forbidden                           |
| 404         | Resource not found                         |
| 409         | Conflict                                   |
| 412         | Precondition failed                        |
| 500         | Internal server error                      |

## **16. Verify which APIs your server supports**

Do not assume that every FHIR R4 interaction is implemented merely because the resource type exists.

Run:

```
GET {{FHIR_BASE_URL}}/metadata
```

Inspect the returned CapabilityStatement.

Check:

- `rest.resource[].type`
- `rest.resource[].interaction[].code`
- `rest.resource[].searchParam`
- `rest.interaction[].code`

This tells you which resource types, interactions and search parameters your deployed server actually advertises.

Official documentation: [FHIR R4 REST API specification](https://hl7.org/fhir/R4/http.html?utm_source=chatgpt.com).

## **17. Recommended Postman test sequence**

Use this order to validate your deployment end to end.

**FHIR API testing checklist**

## **0/11**

GET /metadata – Verify FHIR R4

POST /Patient – Create Patient

GET /Patient/{id} – Retrieve Patient

GET /Patient?name=Rahul – Search Patient

PUT /Patient/{id} – Update Patient

POST /Observation – Create vital sign

GET /Observation?patient={id} – Search observations

POST /Encounter – Create encounter

POST /Condition – Create diagnosis

GET /Patient/{id}/\_history – Verify history

POST / – Test transaction Bundle

## **18. Official FHIR references**

1. [FHIR R4 Specification](https://hl7.org/fhir/R4/?utm_source=chatgpt.com).
2. [Patient Resource](https://hl7.org/fhir/R4/patient.html?utm_source=chatgpt.com).
3. [Observation Resource](https://hl7.org/fhir/R4/observation.html?utm_source=chatgpt.com).
4. [Encounter Resource](https://hl7.org/fhir/R4/encounter.html?utm_source=chatgpt.com).
5. [Condition Resource](https://hl7.org/fhir/R4/condition.html?utm_source=chatgpt.com).
6. [FHIR REST API Interactions](https://hl7.org/fhir/R4/http.html?utm_source=chatgpt.com).

**Security note:** Your current FHIR endpoint has authentication disabled. Do not use real patient information or expose this configuration as a production service.

I can also prepare a complete importable Postman collection (`.json`) containing these FHIR R4 requests, sample payloads, and automatic Patient ID extraction.
