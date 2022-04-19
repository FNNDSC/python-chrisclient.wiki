# `chrisclient` Python3 programmatic interface example.

This example illustrates the use of file uploads, plugin instances, pipelines and workflows APIs.


## Preconditions


### Clone some necessary repos in your work directory

```bash
mkdir ~/pipelines_worflows_example
cd ~/pipelines_worflows_example
git clone https://github.com/FNNDSC/CHRIS_docs.git
git clone https://github.com/FNNDSC/SAG-anon.git
git clone https://github.com/FNNDSC/ChRIS_ultron_backEnd.git
```

### Instantiate a CUBE instance:

```bash
cd ChRIS_ultron_backEnd
./unmake.sh; sudo rm -fr CHRIS_REMOTE_FS; rm -fr CHRIS_REMOTE_FS; ./make.sh -U -I -i 
cd ..
```

### Create a new Python virtual environment and install the ChRIS client 
```bash
mkvirtualenv test
pip install -U python-chrisclient
```


## Instantiate the client:

```python
from chrisclient import client

cl = client.Client('http://localhost:8000/api/v1/', 'cube', 'cube1234')
```

## Methods usage

