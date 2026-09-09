The Upload WillisPipeline Output function allows users of WillisPipeline to securely submit pipeline outputs to Brooklyn Health. Uploading your results enables automated population within the Willis platform for interactive visualization and downstream clinical analysis.

Calling this function initiates an encrypted data transfer to Willis servers. Upload performance depends on your local network connection speed. When supported by the runtime environment, a real-time progress bar will display during the upload process.

## Usage

```py
import willisapi_client as willisapi

summary = willisapi.processed_upload(
    api_key="your_api_key_here",
    csv_path="path/to/input.csv",
    output_path="path/to/pipeline_output/",
    score_type="rater"
)

print(summary)
```

### Arguments

* `api_key` (str): Personal access token provided by Brooklyn Health  
* `csv_path` (str): File path to the prepared CSV file  
* out`p`ut\_path (str): Directory path where WillisPipeline outputs are saved  
* `score_type` (str): Source of score, either ‘rater’ or ‘reviewer’

### Returns

* `summary`: a dictionary containing the summary and status of the upload results

