The Upload COA data function allows third-parties to securely share clinical data with Brooklyn Health for downstream work. 

Calling this function initiates an encrypted data transfer to Willis servers. Upload performance depends on your local network connection speed.

## Usage

```py
import willisapi_client as willisapi

summary = willisapi.coa_upload(
    api_key="your_api_key_here",
    json_path="path/to/json_file.json"
)

print(summary)
```

### Arguments

* `api_key` (str): Personal access token provided by Brooklyn Health  
* `json_path` (str): File path to the prepared JSON file  
* `force_upload` (bool, optional): Replace existing data; default is False  
* `dcr_upload` (bool, optional): Update data following DCR; default is False

### Returns

* `summary`: A dictionary containing summary and status of the upload results

## JSON preparation

Prior to calling the function, the user must prepare a JSON file that organizes data prior to upload. 

The JSON structure is designed to follow [CDISC ODM standard v1.3](https://www.cdisc.org/standards/foundational/odm-xml/odm-v13), with the following hierarchy:

```
ClinicalData
└─ SubjectData
    └─ StudyEventData
        └─ FormData
            └─ ItemGroupData
```

### ClinicalData

* `StudyOID` (str): Study identifier, e.g. “ACME001”  
* `MetaDataVersionOID` (str): CRF version data was collected under, e.g. “v1”

### SubjectData

* `SubjectKey` (str, optional): Unique participant identifier, e.g. “8596358521489652”  
* `SubjectName` (str): Participant ID, specific to the study, e.g “001”  
* `SubjectStatus` (str, optional): Participant status, e.g., “active”  
* `SiteRef.LocationOID` (str, optional): Unique site identifier, e.g. “5896587425856588”  
* `SiteRef.StudySiteName` (str, optional): Site organization name, e.g. “Acme Clinical”  
* `SiteRef.SiteNumber` (str): Site ID, specific to the study, e.g. “001”

### StudyEventData

* `StudyEventOID` (str): Unique visit identifier, e.g. “Day14”  
* `InstanceName` (str): Visit name, e.g. “Day 14”  
* `StudyEventRepeatKey` (str, optional): Visit iteration, e.g. “1”; default \= 1
* `StudyEventDateTime.WindowStart` (str, optional): Expected visit start time, e.g. “2026-09-08T00:00:00Z”
* `StudyEventDateTime.WindowEnd` (str, optional): Expected visit end time, e.g. “2026-09-09T00:00:00Z”
* `StudyEventDateTime.ActualStart` (str, optional): Actual visit start time, e.g. “2026-09-08T09:00:00Z”
* `StudyEventDateTime.ActualEnd` (str, optional): Actual visit end time, e.g. “2026-09-08T11:00:00Z”

### FormData

* `FormOID` (str): Unique COA identifier, e.g. “MADRS”  
* `FormRepeatKey` (str, optional): COA iteration, e.g. “1”; default \= 1
* `FormLanguage` (str): Form language code, e.g. “en-US”; Supported language codes are available [here](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html).
* `FormDateTime.ActualStart` (str): Form start time, e.g. “2026-09-08T09:30:00Z”
* `FormDateTime.ActualEnd` (str): Form submission time, e.g. “2026-09-08T10:00:00Z”
* `ReporterRef.ReporterType` (str, optional):, e.g. “data_originator” or “reporting_facilitator”; default = “data_originator”
* `ReporterRef.ReporterOID` (str): Reporter email address, e.g. “jane.smith@clinic.com”
* `ReporterRef.ReporterName` (str, optional): Reporter full name, e.g. “Jane Smith”

### ItemGroupData

* `ItemGroupOID` (str): COA name, e.g. “MADRS”  
* `ItemData`  
  * `ItemOID` (str): Data identifier, e.g. “MADRS01\_SCORE”, “MADRS01\_NOTES\_PATH”, “MADRS01\_NOTES\_TEXT”, “MADRS\_RECORDING\_PATH”  
  * `Value`(str): Data value, e.g. “4”, “/path/to/file.txt”, “notes”, “/path/to/file.mp4”

Supported file types for item notes are TXT, PDF, JPEG, and PNG.  
Supported file types for recordings are WAV, MP3, MP4, and MOV.

## JSON example

The JSON file below demonstrates how a MADRS record would be uploaded alongside item-level notes and an audio recording split into two files.

```json
{
  "ClinicalData": {
    "StudyOID": "ACM001",
    "MetaDataVersionOID": "12345",
    "SubjectData": [
      {
        "SubjectKey": "001",
        "SubjectName": "",
        "SubjectStatus": "",
        "SiteRef": {
          "LocationOID": "9be6d6ca-7683-4363-a455-112efb396cc1",
          "StudySiteName": "Site name",
          "SiteNumber": "1234"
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
                "ReporterRef": {
                  "ReporterType": "data_originator",
                  "ReporterOID": "jane.smith@clinic.com",
                  "ReporterName": "Jane Smith"
                },
                "ItemGroupData": [
                  {
                    "ItemGroupOID": "IG.MADRS",
                    "ItemData": [
                      {
                        "ItemOID": "IT.MADRS.MADRS01_SCORE",
                        "Value": "3"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS02_SCORE",
                        "Value": "2"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS03_SCORE",
                        "Value": "4"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS04_SCORE",
                        "Value": "1"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS05_SCORE",
                        "Value": "2"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS06_SCORE",
                        "Value": "3"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS07_SCORE",
                        "Value": "2"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS08_SCORE",
                        "Value": "1"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS09_SCORE",
                        "Value": "0"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS10_SCORE",
                        "Value": "0"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS01_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS02_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS03_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS04_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS05_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS06_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS07_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS08_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS09_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS10_NOTES_PATH",
                        "Value": "/path/to/file.txt"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS_RECORDING_PATH.0",
                        "Value": "/path/to/file.mp4"
                      },
                      {
                        "ItemOID": "IT.MADRS.MADRS_RECORDING_PATH.1",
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
}
```

