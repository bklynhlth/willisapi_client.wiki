<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.601 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Mon Aug 21 2023 13:44:28 GMT-0700 (PDT)
* Source doc: Home
* Tables are currently converted to HTML tables.
----->


Welcome to the Github Wiki for the WillisAPI Client, the official python interface for interacting with Brooklyn Health’s WillisAPI. Here, you will find setup and user instructions. 


### Gaining access

Before you can get started with WillisAPI, you will need to have an account with Brooklyn Health. If you don’t have one just yet and are interested in using the API, be sure to [getintouch@brooklyn.health](mailto:getintouch@brooklyn.health). 

If you already have an account, you should have received an email from [no-reply@verificationemail.com](mailto:no-reply@verificationemail.com) with account setup instructions. Click on the link in the email to finish creating your account.


### Getting started

Use of the WillisAPI assumes that your system...

To install the client, simply run: 

`pip install willisapi_client`.

Then, enter a python environment. From there, you’ll want to run:


```
import willisapi_client as willisapi
```


See below for instructions on login, upload, and download.


### Login and access key

Once you are in a python environment, use the following function to log in:


```
key, expiration = willisapi.login(username, password)
```


Your username is your email. Enter the same password used during account setup.

The function will return:



* `key`: This is the access key that will be required to use the subsequent upload and download functions. To ensure security, this key is only valid for 24 hours.
* `expiration`: In here, the time, in minutes, until the key expires is stored. It’s an optional output.


### Uploading data

To upload data, use the following function:


```
summary = wc.upload(key,'data.csv')
```


Enter the `key` that was saved during login.

`data.csv` is where you will provide information on the data you wish to upload. It is a CSV organized in the following format:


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
  </tr>
</table>


In this CSV:



* `project_name`: This is the name of the project or study for which you are uploading data. Please note that it is critical this value remains exactly the same for a given project. Otherwise, data will be categorized separately in Brooklyn Health’s backend and may not get processed.
* `pt_id_external`: This is the unique identifier of the participant, specified by the user. FYI: Brooklyn Health creates its own unique identifier that is used internally.
* `file_path`: This is the _local_ path for the file that you are trying to upload. Please enter the full file path, _including the file extension _(e.g., .wav, .mp4, etc.)
* `time_collected` (optional): This is the time at which the data was originally collected, written in the format YYYY-MM-DD. Though optional, it is necessary for datasets with repeated measures.
* `workflow_tag`: This tag determines the processing workflow the file uploaded will undergo. The workflow tag will be provided to you by your technical contact at Brooklyn Health.

A sample CSV file is saved in the Github repo in the folder sample_csv. We recommend you use that sample CSV as a starting point and fill it in with information on the data you are trying to upload.

Once you run the function, it will first check to ensure all information provided is as expected. Then, it will start to securely upload data to Brooklyn Health’s servers. The speed at which this happens depends on your internet upload speed. In interfaces that allow it, a progress bar will be displayed showing the upload.

Once the upload is complete, the `summary` output will detail the results of the upload. It will include a list of all files that were uploaded successfully. Importantly, if any uploads failed, those files will be listed as well.

After the upload, Brooklyn Health will begin to process data that was uploaded. In case of large uploads, your technical contact at Brooklyn Health will inform you when the processing is complete, at which point, you can proceed to downloading the output measures.


### Downloading measures

To download processed measures, use the following function:


```
measures = willisapi.download(key, project_name = 'project_name')
```


When this function is triggered, we will start to collate the measures calculated from all data from the specified project into a dataframe. This dataframe will be returned in `measures`, which will be formatted as shown below:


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
