
PydriveV3 is python wrapper over the google client library. PydriveV3 is used for server to server communication where intermediate use interaction is not required. We use Google's service account for this application.
Please follow steps [here](https://support.google.com/a/answer/7378726?hl=en) to create a service account


# List all files
`from pydriveV3 import Client`

`client = Client('service_credentials.json')`

`files = client.get_all_files()`
