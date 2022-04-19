## `chrisclient` Python programmatic interface example

This example illustrates the use of the client's file uploads, plugin instances, pipelines and workflows APIs.


### Preconditions


#### Clone some necessary repos in your work directory

```bash
mkdir ~/pipelines_worflows_example
cd ~/pipelines_worflows_example
git clone https://github.com/FNNDSC/CHRIS_docs.git
git clone https://github.com/FNNDSC/SAG-anon.git
git clone https://github.com/FNNDSC/ChRIS_ultron_backEnd.git
```

#### Instantiate a CUBE instance and upload plugins:

```bash
cd ChRIS_ultron_backEnd
./unmake.sh; sudo rm -fr CHRIS_REMOTE_FS; rm -fr CHRIS_REMOTE_FS; ./make.sh -U -I -i 
./postscript.sh 
cd ..
```

#### Create a new Python3 virtual environment and install the ChRIS client 
```bash
mkvirtualenv test
pip install -U python-chrisclient
```


### Python programmatic interface example


#### Load `DICOM anonymization` and `FreeSurfer with Report and Overlays` pipelines' data

```python
import json

dicom_anon_data = None
with open('CHRIS_docs/pipelines/source/DICOM_anonymization.json') as f:
    dicom_anon_data = json.load(f)
    dicom_anon_data['plugin_tree'] = json.dumps(dicom_anon_data['plugin_tree'])

fs_report_overlay_data = None
with open('CHRIS_docs/pipelines/source/freesurfer_overlaysAndReport.json') as f:
    fs_report_overlay_data = json.load(f)
    fs_report_overlay_data['plugin_tree'] = json.dumps(fs_report_overlay_data['plugin_tree'])
```

#### Instantiate the client:

```python
from chrisclient import client

cl = client.Client('http://localhost:8000/api/v1/', 'cube', 'cube1234')
```

#### Create `DICOM anonymization` and `FreeSurfer with Report and Overlays` pipelines:

```python
dicom_anon_pipeline = cl.create_pipeline(dicom_anon_data)
fs_report_overlay_pipeline = cl.create_pipeline(fs_report_overlay_data)
```