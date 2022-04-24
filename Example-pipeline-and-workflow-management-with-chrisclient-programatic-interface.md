## `chrisclient` Python programmatic interface example

This example illustrates the use of the client's file uploads, plugins, plugin instances, pipelines and workflows APIs.


### Preconditions


#### Clone some necessary repos in your work directory

```bash
mkdir ~/pipelines_worflows_example
cd ~/pipelines_worflows_example
git clone https://github.com/FNNDSC/CHRIS_docs.git
git clone https://github.com/FNNDSC/SAG-anon.git
git clone https://github.com/FNNDSC/ChRIS_ultron_backEnd.git
```

#### Instantiate a CUBE instance:

```bash
cd ChRIS_ultron_backEnd
./unmake.sh; sudo rm -fr CHRIS_REMOTE_FS; rm -fr CHRIS_REMOTE_FS; ./make.sh -U -I -i 
```

#### Upload plugins required by [DICOM anonymization](https://github.com/FNNDSC/CHRIS_docs/blob/master/pipelines/source/DICOM_anonymization.json) and [FreeSurfer with Report and Overlays](https://github.com/FNNDSC/CHRIS_docs/blob/master/pipelines/source/freesurfer_overlaysAndReport.json) pipelines:

```bash
./postscript.sh # make sure you modify this script to include the required plugin names and versions 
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

The returned pipeline dictionaries contain their pipeline `id` and metadata. For instance `dicom_anon_pipeline` dictionary:

```python
{'id': 3, 'name': 'DICOM anonymization', 'locked': False, 'authors': 'Rudolph Pienaar<rudolph.pienaar@childrens.harvard.edu', 'category': 'Medical Imaging', 'description': 'Anonymize an input directory of DICOM files -- also create two branches side branches of extracted DICOM tag info.', 'owner_username': 'cube', 'creation_date': '2022-04-24T18:05:06.867808-04:00', 'modification_date': '2022-04-24T18:05:06.867834-04:00'}
```


#### Upload DICOM files to CUBE:

```python
import os 

for (dirpath, dirnames, filenames) in os.walk('SAG-anon'):
    dicom_files = [os.path.join(dirpath, f) for f in filenames if f.endswith('.dcm')]
    break
for f in dicom_files:
    cl.upload_file(os.path.join('cube/uploads', f), f)
```

#### Create a feed with previously uploaded DICOM files using `pl-dircopy` `fs` plugin:

```python
hits = cl.get_plugins({'name': 'pl-dircopy'})
dircopy_id = hits['data'][0]['id'] 
dircopy_inst = cl.create_plugin_instance(dircopy_id, {'dir': 'cube/uploads/SAG-anon/'})
```

#### Attach `DICOM anonymization` workflow to previous `pl-dircopy` plugin instance:

```python
previous_inst_id = dircopy_inst['id']
pipeline_id = dicom_anon_pipeline['id']
# attempt to fetch all parameters in a single request by setting a very high limit
response = cl.get_pipeline_default_parameters(pipeline_id, {'limit': 1000})
nodes = cl.compute_workflow_nodes_info(response['data'])
dicom_anon_workflow = cl.create_workflow(pipeline_id, {'previous_plugin_inst_id': previous_inst_id, 'nodes_info': json.dumps(nodes)})
```

#### Attach `FreeSurfer with Report and Overlays` workflow to `pl-pfdicom_tagsub` plugin instance from previous workflow:

```python
created_plg_inst_id_list = dicom_anon_workflow['created_plugin_inst_ids'].split(',')
hits = cl.get_plugin_instances({'root_id': created_plg_inst_id_list[0], 'plugin_name': 'pl-pfdicom_tagsub'})
previous_inst_id = hits['data'][0]['id']
pipeline_id = fs_report_overlay_pipeline['id']
# attempt to fetch all parameters in a single request by setting a very high limit
response = cl.get_pipeline_default_parameters(pipeline_id, {'limit': 1000})
nodes = cl.compute_workflow_nodes_info(response['data'])
fs_report_overlay_workflow = cl.create_workflow(pipeline_id, {'previous_plugin_inst_id': previous_inst_id, 'nodes_info': json.dumps(nodes)})
```