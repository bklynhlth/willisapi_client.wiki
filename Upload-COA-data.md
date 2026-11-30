The Upload COA data function allows third-parties to securely share clinical data with the Willis platform for downstream work.

Calling this function initiates an encrypted data transfer to Willis servers. Upload performance depends on your local network connection speed.

## Usage

```py
import willisapi_client as willisapi

summary = willisapi.coa_upload(
    api_key="your_api_key_here",
    json_path="path/to/json_file.json",
    action="c",
    env="dev"
)

print(summary)
```

### Parameters

* `api_key` (str): Personal access token provided by Brooklyn Health
* `json_path` (str): File path to the prepared JSON file
* `action` (str, optional): Specifies data processing mode; default is “create” or “c”
  * `create`/`c`: Upload new data
  * `update`/`u`: Update study data based on standard operating procedure, like participant status, WindowStart
  * `update.overwrite`/`u.ow`: Replace existing data
  * `update.dcr`/`u.dcr`: Update data following DCR, update only in clinical scores
  * `reconcile`/`rc`: Reconcile study data, upload missing records and flag mismatches
* `env` (str, optional): The target environment for the API request; default is "prod".

### Exception handling

The function raises a `WillisException` whenever an API request fails, allowing errors to be handled explicitly using a `try`/`except` block.

```py
import willisapi_client as willisapi
from willisapi_client import WillisException

try:
    summary = willisapi.coa_upload(
        api_key="your_api_key_here",
        json_path="path/to/json_file.json",
        action="c",
        env="preview"
    )
except WillisException as e:
    print(e.status)
    print(e.code)
    print(e.message)
    print(e.records)
```

The `WillisException` returns the following details:

* `status`: Overall request status (success or failure).
* `code`: Code identifying the request result.
* `message`: Description of the request result or error.
* `records`: Status and error details for an individual COA record.

### Returns

* `dict`: A dictionary containing summary and status of the upload results

## JSON preparation

Prior to calling the function, the user must prepare a JSON file that organizes data prior to upload.

The JSON structure is designed to follow [CDISC ODM standard v1.3](https://www.cdisc.org/standards/foundational/odm-xml/odm-v13), with the following hierarchy:

```
AdminData
└─ Location
ClinicalData
└─ SubjectData
    └─ StudyEventData
        └─ FormData
            └─ AuditRecord
            └─ ItemGroupData
```

### AdminData

* `StudyOID` (str): Study identifier, e.g. “ACME001”

### Location

* `OID` (str): Unique organization identifier, e.g. “5896587425856588”
* `Name` (str): Organization name e.g. “Acme Clinical”
* `Number` (str): Organization ID, specific to the study, e.g. “001”
* `LocationType` (str): Organization type, e.g. “Site”, “Sponsor”, “CRO”, “Lab” and “other”; default is “Site”

### ClinicalData

* `MetaDataVersionOID` (str): CRF version data was collected under, e.g. “v1”

### SubjectData

* `SubjectKey` (str): Participant ID, specific to the study, e.g “001”
* `SubjectStatus` (str): Participant status, e.g., “screening”, “screen_failed”, “active”, “terminated” and “completed”
* `SubjectStatusUpdateDateTime` (str): Participant status update timestamp, e.g. “2026-09-08T09:00:00Z”
* `SiteRef.LocationOID` (str): Site identifier from LocationRef.LocationOID, e.g. “5896587425856588”

### StudyEventData

* `StudyEventOID` (str): Unique visit identifier, e.g. “SE.SCREENING”
* `InstanceName` (str): Visit name, e.g. “screening”
* `StudyEventRepeatKey` (str): Visit iteration, e.g. “1”
* `StudyEventDateTime.WindowStart` (str): Expected visit start time, e.g. “2026-09-08T00:00:00Z”
* `StudyEventDateTime.WindowEnd` (str): Expected visit end time, e.g. “2026-09-09T00:00:00Z”
* `StudyEventDateTime.ActualStart` (str): Actual visit start time, e.g. “2026-09-08T09:00:00Z”
* `StudyEventDateTime.ActualEnd` (str): Actual visit end time, e.g. “2026-09-08T11:00:00Z”

### FormData

* `FormOID` (str): Unique COA identifier, e.g. “F.MADRS”
* `FormRepeatKey` (str): COA iteration, e.g. “1”
* `FormLanguage` (str): Form language code, e.g. “en-US”; Supported language codes are available [here](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html).
* `FormDateTime.ActualStart` (str): Form start time, e.g. “2026-09-08T09:30:00Z”
* `FormDateTime.ActualEnd` (str): Form submission time, e.g. “2026-09-08T10:00:00Z”

### Signature

* `UserRef.UserOID` (str): Unique identifier of the user who will administer and submit the COA. e.g. email address
* `LocationRef.LocationOID` (str): Site identifier from LocationRef.LocationOID, e.g. “5896587425856588”
* `DateTimeStamp` (str): COA submission time, e.g. “2026-09-08T10:00:00Z”

### ItemGroupData

* `ItemGroupOID` (str): Identifier for the data group, e.g. “IG.ITEMS” and “IG.ATTACHMENTS”
* `ItemData`
  * `ItemOID` (str): Data identifier, e.g. “IT.01.REPSAD”, “IT.NOTES_PATH.0”, “IT.RECORDING_PATH.0”
  * `Value`(str): Data value, e.g. “4”, “/path/to/file.txt”, “/path/to/file.mp4”

Supported file types for item notes are TXT, PDF, JPEG, and PNG.  
Supported file types for recordings are WAV, MP3, MP4, and MOV.

## Required fields by action

| Section | Field | c | u | u.ow | u.dcr | rc |
|---|---|---|---|---|---|---|
| **AdminData** | | | | | | |
| | `StudyOID` | Yes | Yes | Yes | Yes | Yes |
| Location | `OID` | Yes | Yes | Yes | Yes | Yes |
| | `Name` | Yes | Yes | Yes | Yes | Yes |
| | `Number` | Yes | Yes | Yes | Yes | Yes |
| | `LocationType` | Optional | Optional | Optional | Optional | Optional |
| **ClinicalData** | | | | | | |
| | `MetaDataVersionOID` | Optional | Optional | Optional | Optional | Optional |
| SubjectData | `SubjectKey` | Yes | Yes | Yes | Yes | Yes |
| | `SubjectStatus` | Optional | Optional | Optional | Optional | Optional |
| | `SubjectStatusUpdateDateTime` | Optional | Optional | Optional | Optional | Optional |
| | `SiteRef.LocationOID` | Yes | Yes | Yes | Yes | Yes |
| StudyEventData | `StudyEventOID` | Yes | Optional | Yes | Yes | Optional |
| | `InstanceName` | Yes | Optional | Optional | Optional | Optional |
| | `StudyEventRepeatKey` | Optional | Optional | Optional | Optional | Optional |
| | `WindowStart` | Optional | Optional | Optional | Optional | Optional |
| | `WindowEnd` | Optional | Optional | Optional | Optional | Optional |
| | `ActualStart` | Optional | Optional | Optional | Optional | Optional |
| | `ActualEnd` | Optional | Optional | Optional | Optional | Optional |
| FormData | `FormOID` | Yes | No | Optional | Optional | Optional |
| | `FormRepeatKey` | Optional | No | Optional | Optional | Optional |
| | `FormLanguage` | Yes | No | Optional | Optional | Optional |
| | `ActualStart` | Yes | No | Optional | Optional | Optional |
| | `ActualEnd` | Yes | No | Optional | Optional | Optional |
| Signature | `UserRef.UserOID` | Yes | No | Optional | Optional | Optional |
| | `LocationRef.LocationOID` | Yes | No | Optional | Optional | Optional |
| | `DateTimeStamp` | Yes | No | Optional | Optional | Optional |
| ItemGroupData | `ItemGroupOID` | Yes | No | Optional | Optional | Optional |
| | `ItemData.ItemOID` | Yes | No | Optional | Optional | Optional |
| | `ItemData.Value` | Yes | No | Optional | Optional | Optional |

Note: These required-field checks will be enforced as validation rules in both the WillisClient and API.

## JSON example

The JSON file below demonstrates how a MADRS record would be uploaded alongside item-level notes and an audio recording split into two files.

```json
{
  "AdminData": {
    "StudyOID": "ACM001",
    "Location": [
      {
        "OID": "9be6d",
        "Name": "Acme Clinical",
        "Number": "Site101",
        "LocationType": "Site"
      }
    ]
  },
  "ClinicalData": [
    {
      "MetaDataVersionOID": "12345",
      "SubjectData": [
        {
          "SubjectKey": "001",
          "SubjectStatus": "active",
          "SubjectStatusUpdateDateTime": "2026-09-08T09:11:00Z",
          "SiteRef": {
            "LocationOID": "9be6d"
          },
          "StudyEventData": [
            {
              "StudyEventOID": "SE.SCREENING",
              "InstanceName": "screening",
              "StudyEventRepeatKey": "1",
              "StudyEventDateTime": {
                "WindowStart": "2026-09-08T09:00:00Z",
                "WindowEnd": "2026-09-09T00:00:00Z",
                "ActualStart": "2026-09-08T09:00:00Z",
                "ActualEnd": "2026-09-08T11:30:00Z"
              },
              "FormData": [
                {
                  "FormOID": "F.MADRS",
                  "FormRepeatKey": "1",
                  "FormLanguage": "en-US",
                  "FormDateTime": {
                    "ActualStart": "2026-09-08T09:15:00Z",
                    "ActualEnd": "2026-09-08T10:15:00Z"
                  },
                  "Signature": {
                    "UserRef": {
                      "UserOID": "jane.smith@clinic.com"
                    },
                    "LocationRef": {
                      "LocationOID": "9be6d"
                    },
                    "DateTimeStamp": "2026-09-08T10:15:05Z"
                  },
                  "ItemGroupData": [
                    {
                      "ItemGroupOID": "IG.ITEMS",
                      "ItemData": [
                        {
                          "ItemOID": "IT.01.REPSAD",
                          "Value": "3"
                        },
                        {
                          "ItemOID": "IT.02.APPSAD",
                          "Value": "2"
                        },
                        {
                          "ItemOID": "IT.03.INTENS",
                          "Value": "4"
                        },
                        {
                          "ItemOID": "IT.04.REDSLP",
                          "Value": "1"
                        },
                        {
                          "ItemOID": "IT.05.REDAPP",
                          "Value": "2"
                        },
                        {
                          "ItemOID": "IT.06.CONDIF",
                          "Value": "3"
                        },
                        {
                          "ItemOID": "IT.07.LASSIT",
                          "Value": "2"
                        },
                        {
                          "ItemOID": "IT.08.INAFEL",
                          "Value": "1"
                        },
                        {
                          "ItemOID": "IT.09.PESTHT",
                          "Value": "0"
                        },
                        {
                          "ItemOID": "IT.10.SUITHT",
                          "Value": "0"
                        }
                      ]
                    },
                    {
                      "ItemGroupOID": "IG.ATTACHMENTS",
                      "ItemData": [
                        {
                          "ItemOID": "IT.NOTES_PATH.0",
                          "Value": "/path/to/file.txt"
                        },
                        {
                          "ItemOID": "IT.NOTES_PATH.1",
                          "Value": "/path/to/file.txt"
                        },
                        {
                          "ItemOID": "IT.RECORDING_PATH.0",
                          "Value": "/path/to/file.mp4"
                        },
                        {
                          "ItemOID": "IT.RECORDING_PATH.1",
                          "Value": "/path/to/file.mp4"
                        }
                      ]
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

The JSON file below demonstrates how a Data Change Request (DCR) update can be used to update existing data based on the DCR.

```json
{
  "AdminData": {
    "StudyOID": "ACM001",
    "Location": [
      {
        "OID": "9be6d",
        "Name": "Acme Clinical",
        "Number": "Site101",
        "LocationType": "Site"
      }
    ]
  },
  "ClinicalData": [
    {
      "MetaDataVersionOID": "12345",
      "SubjectData": [
        {
          "SubjectKey": "001",
          "SubjectStatus": "",
          "SubjectStatusUpdateDateTime": "",
          "SiteRef": {
            "LocationOID": "9be6d"
          },
          "StudyEventData": [
            {
              "StudyEventOID": "SE.SCREENING",
              "InstanceName": "screening",
              "StudyEventRepeatKey": "1",
              "StudyEventDateTime": {
                "WindowStart": "2026-09-08T09:00:00Z",
                "WindowEnd": "2026-09-09T00:00:00Z",
                "ActualStart": "2026-09-08T09:00:00Z",
                "ActualEnd": "2026-09-08T11:30:00Z"
              },
              "FormData": [
                {
                  "FormOID": "F.MADRS",
                  "FormRepeatKey": "1",
                  "FormLanguage": "en-US",
                  "FormDateTime": {
                    "ActualStart": "2026-09-08T09:15:00Z",
                    "ActualEnd": "2026-09-08T10:15:00Z"
                  },
                  "Signature": {
                    "UserRef": {
                      "UserOID": "jane.smith@clinic.com"
                    },
                    "LocationRef": {
                      "LocationOID": "9be6d"
                    },
                    "DateTimeStamp": "2026-09-08T10:15:05Z"
                  },
                  "ItemGroupData": [
                    {
                      "ItemGroupOID": "IG.ITEMS",
                      "ItemData": [
                        {
                          "ItemOID": "IT.03.INTENS",
                          "Value": "3"
                        }
                      ]
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

The JSON file below demonstrates how data can be modified using the update action.

```json
{
  "AdminData": {
    "StudyOID": "ACM001",
    "Location": [
      {
        "OID": "9be6d",
        "Name": "Acme Clinical",
        "Number": "Site101"
      }
    ]
  },
  "ClinicalData": [
    {
      "SubjectData": [
        {
          "SubjectKey": "001",
          "SubjectStatus": "completed",
          "SubjectStatusUpdateDateTime": "2026-10-01T09:00:00Z",
          "SiteRef": {
            "LocationOID": "9be6d"
          },
          "StudyEventData": [
            {
              "StudyEventOID": "SE.SCREENING",
              "StudyEventDateTime": {
                "ActualEnd": "2026-09-08T09:30:00Z"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

The JSON file below demonstrates how the reconcile operation can sync more than one record.

```json
{
  "AdminData": {
    "StudyOID": "ACM001",
    "Location": [
      {
        "OID": "9be6d",
        "Name": "Acme Clinical",
        "Number": "Site101",
        "LocationType": "Site"
      }
    ]
  },
  "ClinicalData": [
    {
      "MetaDataVersionOID": "12345",
      "SubjectData": [
        {
          "SubjectKey": "001",
          "SubjectStatus": "active",
          "SubjectStatusUpdateDateTime": "2026-09-08T09:11:00Z",
          "SiteRef": {
            "LocationOID": "9be6d"
          },
          "StudyEventData": [
            {
              "StudyEventOID": "SE.SCREENING",
              "InstanceName": "screening",
              "StudyEventRepeatKey": "1",
              "StudyEventDateTime": {
                "WindowStart": "2026-09-08T09:00:00Z",
                "WindowEnd": "2026-09-09T00:00:00Z",
                "ActualStart": "2026-09-08T09:00:00Z",
                "ActualEnd": "2026-09-08T11:30:00Z"
              },
              "FormData": [
                {
                  "FormOID": "F.MADRS",
                  "FormRepeatKey": "1",
                  "FormLanguage": "en-US",
                  "FormDateTime": {
                    "ActualStart": "2026-09-08T09:15:00Z",
                    "ActualEnd": "2026-09-08T10:15:00Z"
                  },
                  "Signature": {
                    "UserRef": {
                      "UserOID": "jane.smith@clinic.com"
                    },
                    "LocationRef": {
                      "LocationOID": "9be6d"
                    },
                    "DateTimeStamp": "2026-09-08T10:15:05Z"
                  },
                  "ItemGroupData": [
                    {
                      "ItemGroupOID": "IG.ITEMS",
                      "ItemData": [
                        {
                          "ItemOID": "IT.01.REPSAD",
                          "Value": "3"
                        },
                        {
                          "ItemOID": "IT.02.APPSAD",
                          "Value": "2"
                        },
                        {
                          "ItemOID": "IT.03.INTENS",
                          "Value": "4"
                        },
                        {
                          "ItemOID": "IT.04.REDSLP",
                          "Value": "1"
                        },
                        {
                          "ItemOID": "IT.05.REDAPP",
                          "Value": "2"
                        },
                        {
                          "ItemOID": "IT.06.CONDIF",
                          "Value": "3"
                        },
                        {
                          "ItemOID": "IT.07.LASSIT",
                          "Value": "2"
                        },
                        {
                          "ItemOID": "IT.08.INAFEL",
                          "Value": "1"
                        },
                        {
                          "ItemOID": "IT.09.PESTHT",
                          "Value": "0"
                        },
                        {
                          "ItemOID": "IT.10.SUITHT",
                          "Value": "0"
                        }
                      ]
                    },
                    {
                      "ItemGroupOID": "IG.ATTACHMENTS",
                      "ItemData": [
                        {
                          "ItemOID": "IT.NOTES_PATH.0",
                          "Value": "/path/to/file.txt"
                        },
                        {
                          "ItemOID": "IT.NOTES_PATH.1",
                          "Value": "/path/to/file.txt"
                        },
                        {
                          "ItemOID": "IT.RECORDING_PATH.0",
                          "Value": "/path/to/file.mp4"
                        },
                        {
                          "ItemOID": "IT.RECORDING_PATH.1",
                          "Value": "/path/to/file.mp4"
                        }
                      ]
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    },
    {
      "MetaDataVersionOID": "12345",
      "SubjectData": [
        {
          "SubjectKey": "001",
          "SubjectStatus": "active",
          "SubjectStatusUpdateDateTime": "2026-09-08T09:11:00Z",
          "SiteRef": {
            "LocationOID": "9be6d"
          },
          "StudyEventData": [
            {
              "StudyEventOID": "SE.BASELINE",
              "InstanceName": "baseline",
              "StudyEventRepeatKey": "1",
              "StudyEventDateTime": {
                "WindowStart": "2026-09-09T09:00:00Z",
                "WindowEnd": "2026-09-10T00:00:00Z",
                "ActualStart": "2026-09-09T09:00:00Z",
                "ActualEnd": "2026-09-10T11:30:00Z"
              },
              "FormData": [
                {
                  "FormOID": "F.MADRS",
                  "FormRepeatKey": "1",
                  "FormLanguage": "en-US",
                  "FormDateTime": {
                    "ActualStart": "2026-09-09T09:15:00Z",
                    "ActualEnd": "2026-09-09T10:15:00Z"
                  },
                  "Signature": {
                    "UserRef": {
                      "UserOID": "jane.smith@clinic.com"
                    },
                    "LocationRef": {
                      "LocationOID": "9be6d"
                    },
                    "DateTimeStamp": "2026-09-09T10:15:05Z"
                  },
                  "ItemGroupData": [
                    {
                      "ItemGroupOID": "IG.ITEMS",
                      "ItemData": [
                        {
                          "ItemOID": "IT.01.REPSAD",
                          "Value": "5"
                        },
                        {
                          "ItemOID": "IT.02.APPSAD",
                          "Value": "3"
                        },
                        {
                          "ItemOID": "IT.03.INTENS",
                          "Value": "3"
                        },
                        {
                          "ItemOID": "IT.04.REDSLP",
                          "Value": "4"
                        },
                        {
                          "ItemOID": "IT.05.REDAPP",
                          "Value": "2"
                        },
                        {
                          "ItemOID": "IT.06.CONDIF",
                          "Value": "3"
                        },
                        {
                          "ItemOID": "IT.07.LASSIT",
                          "Value": "1"
                        },
                        {
                          "ItemOID": "IT.08.INAFEL",
                          "Value": "4"
                        },
                        {
                          "ItemOID": "IT.09.PESTHT",
                          "Value": "1"
                        },
                        {
                          "ItemOID": "IT.10.SUITHT",
                          "Value": "2"
                        }
                      ]
                    },
                    {
                      "ItemGroupOID": "IG.ATTACHMENTS",
                      "ItemData": [
                        {
                          "ItemOID": "IT.NOTES_PATH.0",
                          "Value": "/path/to/file.txt"
                        },
                        {
                          "ItemOID": "IT.RECORDING_PATH.0",
                          "Value": "/path/to/file.mp4"
                        }
                      ]
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

The JSON response below demonstrates the format returned when a MADRS upload successfully.

```json
{
  "status": "SUCCESS",
  "code": "200",
  "message": "Data uploaded successfully.",
  "records": [
    {
      "StudyOID": "ACM001",
      "SubjectKey": "001",
      "StudyEventOID": "SE.SCREENING",
      "FormOID": "F.MADRS",
      "status": "SUCCESS",
      "code": "200",
      "message": "Data uploaded successfully.",
      "errors": []
    }
  ]
}
```

## Error codes and messages

This section lists the overall API errors and upload-level errors, along with their corresponding messages.

### Overall errors

| Error code | Status  | Message                                                         |
|------------|---------|-----------------------------------------------------------------|
| 200        | SUCCESS | Data uploaded successfully.                                     |
| 200        | PARTIAL | Data partially uploaded.                                        |
| 400        | FAILED  | Data upload failed.                                             |
| 400        | FAILED  | Invalid request. Please check the request payload.              |
| 400        | FAILED  | Required fields are missing from the request.                   |
| 401        | FAILED  | Invalid or missing access token.                                |
| 401        | FAILED  | Access token has expired.                                       |
| 403        | FAILED  | You do not have permission to perform this operation.           |
| 404        | FAILED  | Resource not found.                                             |
| 500        | FAILED  | Internal server error.                                          |
| 503        | FAILED  | The service is temporarily unavailable. Please try again later. |

### Upload-level errors

| Error code | Status  | Message                          |
|------------|---------|----------------------------------|
| 200        | SUCCESS | Data uploaded successfully.      |
| 400        | FAILED  | Data upload failed.              |
| 409        | FAILED  | The record already exists.       |
| 415        | FAILED  | Unsupported attachment type.     |
| 500        | FAILED  | Failed to upload the record.     |
| 502        | FAILED  | Failed to upload the attachment. |