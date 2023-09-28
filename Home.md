Welcome to the Github Wiki for the WillisAPI Client, the official python interface for interacting with Brooklyn Health’s WillisAPI. Here, you will find setup and user instructions. 

![](https://github.com/bklynhlth/willisapi_client/blob/main/images/images001.png)

### Gaining access

Before you can get started with WillisAPI, you will need to have an account with Brooklyn Health. If you don’t have one just yet and are interested in using the API, be sure to [getintouch@brooklyn.health](mailto:getintouch@brooklyn.health). 

If you already have an account, you should have received an email from [no-reply@verificationemail.com](mailto:no-reply@verificationemail.com) with account setup instructions. Click on the link in the email to finish creating your account.


### Getting started

To begin, you have the option to create a virtual environment for the WillisAPI Client. This step is recommended but not mandatory.


```
pip install virtualenv
virtualenv willisapi_client --python=3.9
source willisapi_client/bin/activate
```


**Note**: For stable behavior, it's recommended to utilize any Python version above 3.9.

To install the client, simply run: 


```
pip install willisapi_client
```


Then, **enter a python environment**. From there, you’ll want to run:


```
import willisapi_client as willisapi
```


See below for instructions on login, upload, and download.


### Login and access key

Once you are in a python environment, use the following function to log in:


```
key, expiration = willisapi.login('username', 'password')
```


Your username is your email. Enter the same password used during account setup.

The function will return:



* `key`: This is the access key that will be required to use the API. It is valid for 24 hours.
* `expiration`: The date/time when the key will expire, in the format YYYY-MM-DD-HH-MM-SS.


### Uploading data

To upload data, use the following function:


```
summary = willisapi.upload(key,'data.csv')
```


Enter the `key` that was saved during login.

`data.csv` is where information on the data to be uploaded will be given. 

It is a CSV organized in the following format:


<table>
  <tr>
   <td><code>project_name</code>
   </td>
   <td><code>pt_id_external</code>
   </td>
   <td><code>file_path</code>
   </td>
   <td><code>time_collected</code>
   </td>
   <td><code>workflow_tags</code>
   </td>
   <td><code>language</code>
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


In this CSV:



* `project_name`: This is the name of the project or study for which you are uploading data. Please note that it is critical this value remains exactly the same for a given project. Otherwise, data will be categorized separately in Brooklyn Health’s backend and may not get processed.

* `pt_id_external`: This is the unique identifier of the participant, specified by the user.

* `file_path`: This is the _local_ path for the file that you are trying to upload. Please enter the full file path, _including the file extension _(e.g., .wav, .mp4, etc.).

* `time_collected` (optional): This is the time at which the data was originally collected, written in the format YYYY-MM-DD. Though optional, it is necessary for datasets with repeated measures.

* `workflow_tag`: This tag determines the processing workflow the file uploaded will undergo. The workflow tag will be provided to you by your contact at Brooklyn Health.

* `language`: In cases where the uploaded file contains speech, you will need to specify the language that speech is in. If this column is left empty, the API will assume US English. Otherwise, use the language codes [here](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) to specify the language your file contains.

A sampleCSV file is included in the repo. We recommend you use this as a starting point when creating your own `data.csv`. It will ensure all column headings and subsequent entries are formatted correctly.

After triggering the function, it verifies the provided information before securely uploading data to Brooklyn Health’s servers. Upload speed relies on your internet connection. Where possible, an upload progress bar is displayed.

After uploading, the summary will show successful and failed uploads. If there are failures (some failures are expected in large uploads), you can re-run the command with the same CSV and the API will automatically ignore files that were successfully uploaded in the previous attempt.

If, for any reason, you want to force reupload files that have previously been uploaded, you can use the command in the manner shown below and the API will replace the previously uploaded files.


```
summary = willisapi.upload(key,'data.csv', reupload='force')
```


After uploading, Brooklyn Health will begin to process the data. For large uploads, your Brooklyn Health contact will notify you when processing is complete, allowing you to download the output measures.


### Downloading measures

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

––

Brooklyn Health is a small team of clinicians, scientists, and engineers based in Brooklyn, NY. 

We develop and maintain [OpenWillis](http://www.github.com/bklynhlth/openwillis), an open source python library for digital health measurement. 
