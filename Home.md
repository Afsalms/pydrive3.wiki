
PydriveV3 is python wrapper over the google client library. PydriveV3 is used for server to server communication where intermediate user interaction is not required. We use Google's service account for this application.
Please follow steps [here](https://support.google.com/a/answer/7378726?hl=en) to create a service account.
note: Service account will be the owner of the files and folder created using this application, for listing the file or folder not using this application must be shared with service account email id. Service email is obtained for service credential json file with the key "client_email".

### List all files
`from pydriveV3 import Client`

`client = Client('service_credentials.json')`

`files = client.get_all_files()`
`print(files)`

**sample response**: 

`[{"file_name": "testfile", "id": "1B71BHbdQZGEadadfGj3-BgU9dj6l_PIKRCU8mmF61S1zFY"},`
`{"file_name": "testfile2", "id": "1B71BHbdQZGEadadfGj3-BgU9fgffl_PIKRCU8mmF61S1zFY"}]`

id is the unique identifier used by google drive

### List all folders
`from pydriveV3 import Client`

`client = Client('service_credentials.json')`

`folders = client.get_all_folder()`

`print(folders)`

**sample response**

`[{"file_name": "testfile", "id": "1B71BHbdQZGEadadfGj3-BgU9dj6l_PIKRCU8mmF61S1zFY"},`
`{"file_name": "testfile2", "id": "1B71BHbdQZGEadadfGj3-BgU9fgffl_PIKRCU8mmF61S1zFY"}]`

note: Google drive consider folder as files 

### List starred folder
`from pydriveV3 import Client`

`client = Client('service_credentials.json')`

`folders = client.get_starred_folder()`

`print(folders)`

**sample response**: 

`[{"file_name": "testfile", "id": "1B71BHbdQZGEadadfGj3-BgU9dj6l_PIKRCU8mmF61S1zFY"},`
`{"file_name": "testfile2", "id": "1B71BHbdQZGEadadfGj3-BgU9fgffl_PIKRCU8mmF61S1zFY"}]`

### List starred files

from pydriveV3 import Client

client = Client('service_credentials.json')

files = client.get_starred_files()

print(files)

**sample response**: 

`[{"file_name": "testfile", "id": "1B71BHbdQZGEadadfGj3-BgU9dj6l_PIKRCU8mmF61S1zFY"},`
`{"file_name": "testfile2", "id": "1B71BHbdQZGEadadfGj3-BgU9fgffl_PIKRCU8mmF61S1zFY"}]`

### List trashed folder

`from pydriveV3 import Client`

`client = Client('service_credentials.json')`

`folders = client.get_trashed_folder()`

`print(folders)`

**sample response**: 

`[{"file_name": "testfile", "id": "1B71BHbdQZGEadadfGj3-BgU9dj6l_PIKRCU8mmF61S1zFY"},`
`{"file_name": "testfile2", "id": "1B71BHbdQZGEadadfGj3-BgU9fgffl_PIKRCU8mmF61S1zFY"}]`

### List trashed files

`from pydriveV3 import Client`

`client = Client('service_credentials.json')`

`files = client.get_trashed_files()`

`print(files)`

**sample response**: 

`[{"file_name": "testfile", "id": "1B71BHbdQZGEadadfGj3-BgU9dj6l_PIKRCU8mmF61S1zFY"},`
`{"file_name": "testfile2", "id": "1B71BHbdQZGEadadfGj3-BgU9fgffl_PIKRCU8mmF61S1zFY"}]`

### List shared folder

`from pydriveV3 import Client`

`client = Client('service_credentials.json')`

`folders = client.get_shared_folder()`

`print(folders)`

**sample response**: 

`[{"file_name": "testfile", "id": "1B71BHbdQZGEadadfGj3-BgU9dj6l_PIKRCU8mmF61S1zFY"},`
`{"file_name": "testfile2", "id": "1B71BHbdQZGEadadfGj3-BgU9fgffl_PIKRCU8mmF61S1zFY"}]`

