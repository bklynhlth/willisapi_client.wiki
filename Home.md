<!-----



Conversion time: 0.863 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β35
* Thu Apr 04 2024 08:47:26 GMT-0700 (PDT)
* Source doc: WillisAPI Client Wiki
* Tables are currently converted to HTML tables.
----->


Welcome to the Github Wiki for the WillisAPI Client, the official python interface for interacting with Brooklyn Health’s WillisAPI. Here, you will find setup and user instructions. 


## Gaining access

Before you can get started with WillisAPI, you will need to have an account with Brooklyn Health. If you don’t have one just yet and are interested in using the API, be sure to [getintouch@brooklyn.health](mailto:getintouch@brooklyn.health). 


## Getting started

Before you begin, we recommend you create a virtual environment for the WillisAPI Client. 


```
pip install virtualenv
virtualenv willisapi_client --python=3.10
source willisapi_client/bin/activate
```


**Note**: For stable behavior, it's recommended to use any Python version above 3.10.

To install the client, simply run: 


```
pip install willisapi_client
```


Then, **enter a python environment**. From there, you’ll want to run:


```
import willisapi_client as willisapi
```


See below for instructions on login, upload, and download.


## Login and access key

Once you are in a python environment, use the following function to log in:


```
key, expiration = willisapi.login('username', 'password')
```


Your username is your email. Enter the same password used during account setup.

The function will return:



* `key`: This is the access key that will be required to use the API. It is valid for 24 hours.
* `expiration`: The date/time when the key will expire, in the format YYYY-MM-DD-HH-MM-SS.

## Audio analysis
### Uploading recordings

To upload data, use the following function:


```
summary = willisapi.metadata_upload(key,'data.csv')
```


Enter the `key` that was saved during login.

`data.csv` is where information on the data to be uploaded will be given. 

It is a CSV organized in the following format:


<table>
  <tr>
   <td><code>study_id</code>
   </td>
   <td><code>site_id</code>
   </td>
   <td><code>rater_email</code>
   </td>
   <td><code>participant_id</code>
   </td>
   <td><code>age</code>
   </td>
   <td><code>sex</code>
   </td>
   <td><code>race</code>
   </td>
   <td><code>language</code>
   </td>
   <td><code>visit_name</code>
   </td>
   <td><code>visit_order</code>
   </td>
   <td><code>coa_name</code>
   </td>
   <td><code>coa_item_number</code>
   </td>
   <td><code>coa_item_value</code>
   </td>
   <td><code>time_collected</code>
   </td>
   <td><code>file_path</code>
   </td>
  </tr>
  <tr>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
  </tr>
</table>


In this CSV:



* `study_id`: This is the study identifier, specified by the user as a string.

* `site_id`: This is the site identifier, specified by the user as a string.

* `rater_email`: This is the email address of the rater, used to uniquely identify the rater who administered the assessment.

* `participant_id`: This is the participant identifier, specified by the user as a string.

* `age` (optional): This is the participant's age, specified by the user as a number.

* `sex` (optional): This is the participant's sex, specified by the user as a string.

* `race` (optional): This is the participant's race, specified by the user as a string.

* `language` (optional): This is the participant's language country code (e.g., "en-US").

* `visit_name`: This is the name of the study visit, specified by the user as a string (e.g., "screening").

* `visit_order`: This is the order of the study visit, specified by the user us a number. For example, if the first study visit is screening and the second study visit is baseline, visit_order would be "0" for screening and "1" for baseline.

* `coa_name`: This is the name of the coa, specified by the user as a string (e.g., MADRS).

* `coa_item_number`: This is the coa item number, specified by the user as a number.

* `coa_item_value`: This is the coa item score, specified by the user as a numer.

* `time_collected`: This is the timepoint the coa was collected, formatted as MM/DD/YYYY HH:MM:SS.

* `file_path`: This is the local path for the file that you are trying to upload. Please enter the full file path, _including the file extension.


A sample CSV file is included in the repo. We recommend you use this as a starting point when creating your own `data.csv`. It will ensure all column headings and subsequent entries are formatted correctly.

After triggering the function, it verifies the provided information before securely uploading data to Brooklyn Health’s servers. Upload speed relies on your internet connection. Where possible, an upload progress bar is displayed.

After uploading, the summary will show successful and failed uploads. If there are failures (some failures are expected in large uploads), you can re-run the command with the same CSV and the API will automatically ignore files that were successfully uploaded in the previous attempt.

If, for any reason, you want to force reupload files that have previously been uploaded, you can use the command in the manner shown below and the API will replace the previously uploaded files.


```
summary = willisapi.metadata_upload(key,'data.csv', force_upload=True)
```



### Downloading measures

After uploading, Brooklyn Health will begin to process the data. Your Brooklyn Health contact will notify you when processing is complete, allowing you to download the output measures.

To download processed measures, use the following function:


```
measures = willisapi.download(key, project_name = 'project_name')
```


`project_name` was defined by you in the `data.csv`.

On triggering this function, Brooklyn Health will compile all measures from the specified project into a dataframe. This dataframe, saved as "measures," will be formatted as shown below:


<table>
  <tr>
   <td><code>project_name</code>
   </td>
   <td><code>pt_id_external</code>
   </td>
   <td><code>filename</code>
   </td>
   <td><code>time_collected</code>
   </td>
   <td><code>[measureN]</code>
   </td>
   <td><code>[measureN+1]</code>
   </td>
  </tr>
  <tr>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
   <td><code>...</code>
   </td>
  </tr>
</table>


The table begins with identifiers for the data file, specifically the `project_name`, `pt_id_external`, `filename`, and `time_collected` if originally specified by the user. The remainder of the columns are digital health measures calculated from the data file.

Each of the measure names are described in the [OpenWillis documentation](https://github.com/bklynhlth/openwillis/wiki), specifically in each function’s dedicated page under [List of Functions](https://github.com/bklynhlth/openwillis/wiki/List-of-functions). You can also reach out to your technical contact at Brooklyn Health for help understanding the output variables.

## WillisDiarize

We’re happy to say our diarization correction model reported on [here](https://arxiv.org/pdf/2406.04927) can be accessed through WillisAPI. 

To so do, use the following function:

```
transcript_corrected = willisapi.willis_diarize(key,'transcript.json')
```

Use the `key` from when you logged in. `transcript.json` is the path to a JSON file of a transcription acquired through AWS or WhisperX

Upon triggering this function, Brooklyn Health will process the input transcription using the WillisDiarize model and then return the JSON back to you with corrected speaker labels.

Note: We currently only support transcription JSONs from AWS and WhisperX.

––

Brooklyn Health is a small team of clinicians, scientists, and engineers based in Brooklyn, NY. 

We develop and maintain [OpenWillis](http://www.github.com/bklynhlth/openwillis), an open source python library for digital health measurement. 