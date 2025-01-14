## `chrisclient` Python programmatic interface example

This example illustrates the use of the client's PACS APIs.


### Preconditions


#### Clone some necessary repos in your work directory

```bash
mkdir ~/pacs_example
cd ~/pacs_example
git clone https://github.com/FNNDSC/SAG-anon.git
git clone https://github.com/FNNDSC/ChRIS_ultron_backEnd.git
```

#### Instantiate a CUBE instance:

```bash
cd ChRIS_ultron_backEnd
just
```

#### Upload the SAG-anon DICOM (.dcm) files to the dev Orthanc server

1. In a web browser go to http://localhost:8042/app/explorer.html#upload and click `Select files to upload ...` button
2. Navigate to ~/pacs_example/SAG-anon and select all the `.dcm` files there
3. Click `Start the upload` button



#### Create a new Python3 virtual environment and install the ChRIS client 
```bash
mkvirtualenv test
pip install -U python-chrisclient
```

### Python programmatic interface example for the PACS APIs

#### Instantiate the client:

```python
from chrisclient import client

cl = client.Client('http://localhost:8000/api/v1/', 'cube', 'cube1234')
```