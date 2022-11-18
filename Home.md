# Bb_rest_helper

This library is intended to explore Blackboard´s REST APIs and to help create POCs for integrations. **Please note this tool is not oficially supported by Anthology and no warranties of any kind are provided.**

## DESCRIPTION

The Bb Rest Helper includes 4 classes to simpilfy common API operations with Blackboard APIs;

1. **Get_Config.** This class is used to get configuration variables (url,key,secret)from an external configuration file in Json format. If you are authenticating for more than one API (i.e. Learn and Collaborate) you will need separate configuration files (i.e. learn_config.json and collab_config.json).

2. **Auth_Helper.** This class is used to get the token that then will be used in the API calls. Provides different methods for the different APIs.

3. **Bb_Requests.** This class is used to simplify calls to the Blackboard Rest APIs. Provides methods for GET, POST, PUT, PATCH and DELETE requests. It also provides some other convenience methods to upload and download files from Blackboard Learn.

4. **Bb_Utils.** A set of convenience functions (Logging, printing...), this will be extended over time.

## Changes in NEXT release (V3) --> Expected end of November 22

>⚠️ **DEPRECATION NOTE FOR COLLABORATE RELATED FEATURES IN BB REST HELPER LIBRARY**
>Blackboard Collaborate has been aquired by Class technologies in June 2022. The product is now "Class collaborate" and no longer part of the Anthology portfolio. All methods and documentation references to Collaborate have now been removed for V3. If you still need those, consider using a previous version of the library (2.0.5) but please consider that functionality as deprecated.

## Main features in this release

1. Documentation has been updated and moved to the wiki in github. An effort has been made to provide better and more clear documentation, also making sure that only one version has to be maintained.
2. Improvements to the **Auth_Helper** to automatically request a new token upon expiration
3. Implements **log rotation** to avoid log files affecting script performance in long runs
4. Implements **connection check**. This comes in handy to pause scripts when connectivty is lost
5. Added methods to **write and read csv files** in **Bb_utils**
6. Updated the **starter template** and provided an **starter notebook** for jupyter.
7. Provides a github repository template to make starting a new project easy and convenient.

### Changes to V2

The library continues to evolve with refinements and new use cases. As a personal project, the Bb Rest Helper did not came with much documentation about changes and versions, however, it is also true that changes util this version have been mostly compatible with previous versions (incremental enhancements and fixes) and the history can be checked in the [Github repository](https://github.com/JgregoriBb/Bb_rest_helper)

This version, however, brings some breaking changes, so make sure to review this information before updating;

1. **GET requests support for api pagination** for the sake of simplicity, GET requests for the learn API via the Bb_GET method will now return results from **ALL** pages, while this makes the method heavier to run, it is possible to control the amount of results via parameters (either using query parameters to filter results or directly using the limit). Collaborate GET requests will continue to work as before.

2. **Changes to url/endpoints** until now, some manipulation was required to pass the full endpoint to the Bb_Request calls. In this version, a decision was made to split the base_url and endpoint as separate arguments for the methods. While this involves some refactoring for stuff created with previous versions, it enhances the overall workflows and allowed to build better support for other features such as pagination.

```python
#V.1.X.X
req = Bb_Requests()
base_url = 'your server url'
endpoint = 'API endpoint'
request_url = f'{base_url}{endpoint}'
request = req.Bb_GET(request_url, token, params)
#V.2.X.X
req = Bb_Requests()
base_url = 'your server url'
endpoint = 'API endpoint'
request = req.Bb_GET(base_url,endpoint,token, params)
```

3. **Quick authentication method for Learn and Collaborate** has been included in the Bb_Utils class, it uses the Get_Config and Auth_Helper classes under the hood to provide a convenient one liner that returns the token and the base_url.

```python
utils = Bb_Utils()
quick_auth_learn = utils.quick_auth('./learn_config.json','Learn')
quick_auth_collab = utils.quick_auth('./collab_config.json','Collaborate')
#With this method you have access to the token and the url for each platform
#So it will not be neccesary to hardcode the url or call Get_Config separately
learn_token = quick_auth_learn['token']
collab_token = quick_auth_collab['token']
learn_url = quick_auth_learn['url']
collab_url = quick_auth_collab['url']
```

4. **Added rate limit information to logs on Bb_requests for Learn requests** When performing a request to the learn API using Bb_requests, rate limit information covering API Limit, Remaining API calls and time to reset the API limit is included in the logs. This could not be implemented for Collaborate as it does not provide the same level of information in the response headers

### SETUP

The library was first coded in Python 3.7. with dependencies to the request and PyJWT libraries. It has worked seamlessly with 3.8 and 3.9 and the plan is to continue supporting it and incorporating new features, fixes and enhancements.

The first step is to get the right credentials for the API that you will be using. Depending on the API, the process may be a bit different. We offer a summary, but please check docs.blackboard.com for the full picture.

#### For Blackboard Learn

1. **Register a new application** in the Blackboard developer portal (developer.blackboard.com), grab key, secret and application id.

2. **Configure the application in your Learn instance**. You will need the application id and a user with the right permissions. **DO NOT USE AN ADMIN USER!**

3. **Fill the configuration template (config.json).** You may want to rename to "learn_config.json" to keep track of the changes.

#### For ALLY as a service

1. **You need a client id, key and secret.** At this time, the best way to obtain this information is to engage your Account Executive to discuss pricing and request credentials. As the API continues to grow, this process may change.

2. **Fill the configuration template (config.json).** you may want to rename to "Ally_config.json" to keep track of the changes.

# ENVIRONMENT SETUP

Once you have the right credentials in place and your application is registered (if needed). You need to set up your environment:

**Create a python3 virtual environment.** A virtual environment will provide you with a separate and clean instalation of Python just for the project you are working on, this is really helpful to avoid issues with libraries and dependencies across projects. You can create a virtual environment in Python 3 with venv:

Create a virtual environment by navigating to the desired folder for your application and using the command:

```shell
python3 -m venv path/to/env
```

You can activate this virtual environment by using the command:

```shell
source env/bin/activate
```

You may need to update you pip install as the virtualenv usually is set to default:

```shell
pip3 install --upgrade pip
```

**Install the Bb_rest_helper package from PYPI (using PIP).** It is recomended that you always install the latest version available.

```shell
pip3 install Bb-rest-helper  
```

Once you are done working on your project, you can just deactivate the virtual environment by using:

```shell
deactivate
```

# USAGE

Import the classes that you need!

```python
from Bb_rest_helper import Get_Config
from Bb_rest_helper import Auth_Helper
from Bb_rest_helper import Bb_Requests
from Bb_rest_helper import Bb_Utils
from Bb_rest_helper import Ally_Helper
```

Create an instance of the Get_Config class to get configuration values from a JSON file:

```python
#create an instance of the Get_Config class.
config = Get_Config('./learn_config.json')
#the json file will have the following structure:
     {
    "url":" Your server URL",
    "key":" Your Key",
    "secret":" Your secret"
     }
#Get configuration values
url = config.get_url()
key = config.get_key()
secret = config.get_secret()
```

If using more than one API, you will need to use separate configuration files.

```python
#Get Learn credentials
learn_config = Get_Config('./learn_config.json')
learn_url = learn_config.get_url()
learn_key = learn_config.get_key()
learn_secret = learn_config.get_secret()
```

*Note* that if the path of the configuration file is incorrect, the program will be terminated and an error will be logged. Make sure that your configuration files are in the right path.

Configure the logging, otherwise the application will run, but will not provide any info. To do so create an instance of the Bb_utils class and set the
logging by using the `set_logging()` method.

```python
#Create an instance of the Bb_utils class
utils = Bb_utils()
#Set the logging, default does not require arguments
utils.set_logging()
```

Default logging level is DEBUG, but this can be changed by passing the desired level value to the set_logging method. it is also possible to change the path
for the logs folder, but currently only within the the main folder of the application.

```python
config.set_logging('logging.WARNING','./different_folder')
```

Get the authentication token by creating an instance of the auth method, and then calling the relevant auth function:

```python
#Learn
learn_auth = Auth_Helper(learn_url,learn_key,learn_secret)
learn_token = learn_auth.learn_auth()
#Alternatively you can just get the Learn token using
#the quick_auth one liner method included in Bb_Utils. 
#This method calls Get_Config for you.Note this is NOT valid for ALLY.
utils = Bb_Utils()
quick_auth_learn = utils.quick_auth('./learn_config.json','Learn')
#With this method you have access to the token and the url for each platform
#So it will not be neccesary to hardcode the url or call Get_Config separately
learn_token = quick_auth_learn['token']
learn_url = quick_auth_learn['url']
#Ally
#Note ally is part of a separate class, and different methods apply
ally_auth = Ally_Helper(
     ally_url,
     client_id,
     ally_key,
     ally_secret
)
ally_token = ally_auth.ally_auth()
```

## Example GET call

Create variables for the base_url (your server url) API endpoint url, and the request parameters. Note that from V2 you no longer need to pass an F String with the whole request url (base_url + endpoint)

```python
#Learn GET Courses endpoint and params example
base_url = 'your server url'
courses_endpoint = '/learn/api/public/v3/courses'
params = {
     'limit':'10',
     'fields':'courseId,name,description,ultraStatus'
}
```

If you do not wish to use parameters, just dont pass anthing as params. The library has been updated to have an empty dictionary as a default, so you no longer need to pass {}

The next step is to create an instance of Bb_Requests, then call the Bb_GET method pasing the endpoint, token and parameters as arguments.

```python
#Create an instance of the Bb_Requests class
reqs = Bb_Requests()
#Learn GET example
learn_data = reqs.Bb_GET(base_url,courses_endpoint,learn_token,params)
```

Create an instance of the Bb_utils class, then Use the pretty_printer method to print the results to the console

```python
#Create an instance of the Bb_utils class
utils = Bb_utils()
# Use the pretty printer method to print results to the console
helper.pretty_printer(GET_course)
```

## **POST, PUT, PATCH** requests

**POST, PUT, PATCH**requests need an additional JSON payload, as per the API definition, to be able to create and/or update records, also theright method needs to be selected from the Bb_request class (i.e. Bb_POST for a post request).

```python
#example of a POST to create courses in Learn
base_url = 'your server url'
courses_endpoint = '/learn/api/public/v3/courses'
params = {
     'fields':'courseId,name,description,ultraStatus'
}
payload = {
     "externalId": "Javier_API_003",
     "courseId": "Javier_API_003",
     "name": "Learn helper test",
     "description": "A learn helper test to check if the class works as expectted",
     "organization": False,
     "ultraStatus": "Ultra",
     "availability": {
          "available": "Yes",
          "duration": {
               "type": "Continuous",
          },
     },
}
#POST call
course = reqs.Bb_POST(base_url,courses_endpoint,learn_token,params,payload)
#prints the response
utils.pretty_printer(cours)

```

## Bb_Utils class

Bb_Utils is a class that contains utiliy methods that make our life easier when performing certain common operations with the Blackboard REST APIs such as logging, pretty printing, date formatting or id conversion. This class is somewhat experimental and will be growing over time as the need arises in new projects. Here is a brief explanation of the methods in this class:

The first step to use the methods is to create an instance of the Bb_utils class: `utils = Bb_Utils()`

**set_logging**: Configure the logging, otherwise the application will run, but will not provide any info. To do so create an instance of the Bb_utils class and set the
logging by using the `set_logging()` method.

```python
#Create an instance of the Bb_utils class
utils = Bb_utils()
#Set the logging, default does not require arguments
utils.set_logging()
```

Default logging level is DEBUG, but this can be changed by passing the desired level value to the set_logging method. it is also possible to change the path
for the logs folder, but currently only within the the main folder of the application.

```python
config.set_logging('logging.WARNING','./different_folder')
```

**pretty_printer**: Prints the response from any of the requests methods in a prettified format to the console.

```python
#Example call.
base_url = 'your server url'
courses_endpoint = '/learn/api/public/v3/courses'
courses = reqs.Bb_GET(base_url,courses_endpoint,learn_token,params)
utils.pretty_printer(courses)
```

by default, the method will indent 4 spaces and sort the keys aphabetically, this can be modified by passing `sort_keys = False` as a second argument

```python
utils.pretty_printer(courses, sort_keys = False)
```

**check_course_id**: Checks if a given Learn course exists in the server by taking the external course id as an argument and returs True or False. Please note that the accuracy of this method depends on the externalId being an specific value. It is discouraged to use short, common strings such as "001" or "aaa" as those would likely return many different values.

```python
#Returns True or False.
check_course = utils.(external_course_id)
```

**time_format**: This method is provided to facilitate date formatting when importing dates from  other applications, i.e, dates in excel format, it can take a date string with the following formats

```
DD/MM/YYYY
DD/MM/YYYY HH:MM
DD/MM/YYYY HH:MM:SS
```

optional arguments for date delimiter (default "/") and hour delimiter (default ":")
can be provided. The outcome of the method is:

```python
#YYYY-MM-DDTHH:MM:SS:000Z
formatted_date = utils.time_format(DD/MM/YYYY)
```

**learn_convert_external_id**: This method is used to get the external id of a learn course as an argument and return another field in the get response (usually the course id). We found it is a common operation, particularly when getting a list of courses in a CSV.

```python
#Returns the courseId (default)
converted_id = utils.learn_convert_external_id(
     learn_url,
     learn_token,
     '007687'
)
```

if interested in converting the externalId to another value that can be found in the get response for courses, pass that field name as the last argument for the method

```python
#Returns the dataSourceId instead of the id
conv_id = utils.learn_convert_external_id(
     learn_url,
     learn_token,
     '007687',
     'DataSourceId'
)
```

**quick_auth** This method uses the Get_Config and Auth_Helper classes under the hood to provide a convenient one liner that returns the token and the base_url.

```python
utils = Bb_Utils()
quick_auth_learn = utils.quick_auth('./learn_config.json','Learn')
quick_auth_collab = utils.quick_auth('./collab_config.json','Collaborate')
#With this method you have access to the token and the url for each platform
#So it will not be neccesary to hardcode the url or call Get_Config separately
learn_token = quick_auth_learn['token']
collab_token = quick_auth_collab['token']
learn_url = quick_auth_learn['url']
collab_url = quick_auth_collab['url']
```

**check_connection** This method checks connectivity by using the request module to connect to a host of choice (default google.com). It is also possible to adjust the timeout value (defaut is 5 sec). It is useful for longer script runs, and can be used to pause script until connection resumes or to gracefully shutdown the script if it does not return in some time.

```python
#checks conectivity and returns True if connected and False if not
utils = Bb_Utils()
utils.connection_check()
```

**read_csv** This is a convenience method to read data from a csv file, uses the Python csv module and returns a list where each row is a dict with the column header as key and the content of the field is the value. It takes the path to the csv file to read and optionally a delimiter (default ','). This version returns all the contents for from the csv.

```python
utils = Bb_Utils()
path = './test_read.csv'
reader = utils.read_csv(path)

for r in reader:
    print(r)

#{'header1': 'row1', 'header2': 'row1', 'header3': 'row1', 'header4': 'row1', 'header5': 'row1'}
# As a hint with multiple rows you need to access data as reader[0]['header1']
```

**write_csv** This is a convenience method to write rows to a csv file. If the csv file does not exist it will create it in the desired path, and if it does it will append rows to the existing file. As arguments it takes the path for the file, headers (fieldnames), the data to write and optionally a delimiter (default ',')

```python
path = './test_write.csv'
headers = ['header1','header2','header3']
row_1 = {'header1':'data1','header2':'data2','header3':'data3'}
row_2 = {'header1':'data1-2','header2':'data2-2','header3':'data3-2'}
utils = Bb_Utils()
utils.write_csv(self.path, self.headers, self.row_1)
utils.write_csv(self.path, self.headers, self.row_2)

#note headers are currently needed each time the method is called
```
