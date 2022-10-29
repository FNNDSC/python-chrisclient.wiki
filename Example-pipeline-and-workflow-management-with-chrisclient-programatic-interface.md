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
with open('CHRIS_docs/pipelines/source/DICOM_anonymization_simple.json') as f:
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

The returned dictionaries contain the `id` of the created pipelines and other metadata. For instance `dicom_anon_pipeline` dictionary:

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


#### Search for a plugin with name `pl-dircopy` which is an `fs` plugin:

```python
hits = cl.get_plugins({'name': 'pl-dircopy'})
```

The returned dictionary contains a `data` key whose value is a list of dictionaries which in turn contain the `id` and other metadata for each plugin that matched the search criteria:

```python
{'data': [{'id': 1, 'creation_date': '2022-04-24T17:59:56.873757-04:00', 'name': 'pl-dircopy', 'version': '2.1.1', 'dock_image': 'fnndsc/pl-dircopy', 'public_repo': 'https://github.com/FNNDSC', 'icon': '', 'type': 'fs', 'stars': 0, 'authors': 'FNNDSC <dev@babyMRI.org>', 'title': 'A ChRIS fs app to copy obj storage directories', 'category': 'utility', 'description': 'A plugin fs app to copy one or more obj storage directories', 'documentation': 'http://wiki', 'license': 'MIT', 'execshell': '/usr/local/bin/python', 'selfpath': '/usr/local/bin', 'selfexec': 'dircopy', 'min_number_of_workers': 1, 'max_number_of_workers': 1, 'min_cpu_limit': 1000, 'max_cpu_limit': 2147483647, 'min_memory_limit': 200, 'max_memory_limit': 2147483647, 'min_gpu_limit': 0, 'max_gpu_limit': 0}], 'hasNextPage': False, 'hasPreviousPage': False, 'total': 1}
```


#### Create a feed with previously uploaded DICOM files and using `pl-dircopy` plugin:

```python
dircopy_id = hits['data'][0]['id'] 
dircopy_inst = cl.create_plugin_instance(dircopy_id, {'dir': 'cube/uploads/SAG-anon/'})
```

The returned dictionary contains the `id` of the created plugin instance and other metadata:

```python
{'id': 1, 'title': '', 'compute_resource_name': 'host', 'plugin_id': 1, 'plugin_name': 'pl-dircopy', 'plugin_version': '2.1.1', 'plugin_type': 'fs', 'feed_id': 1, 'start_date': '2022-04-24T18:28:13.272781-04:00', 'end_date': '2022-04-24T18:28:13.272799-04:00', 'output_path': 'cube/feed_1/pl-dircopy_1/data', 'status': 'scheduled', 'summary': '', 'raw': '', 'owner_username': 'cube', 'cpu_limit': 1000, 'memory_limit': 200, 'number_of_workers': 1, 'gpu_limit': 0, 'size': 0, 'error_code': ''}
```


#### Attach `DICOM anonymization` workflow to previous `pl-dircopy` plugin instance:

##### First compute the required `nodes` data structure:

```python
pipeline_id = dicom_anon_pipeline['id']
# attempt to fetch all parameters in a single request by setting a very high limit
response = cl.get_pipeline_default_parameters(pipeline_id, {'limit': 1000})
nodes = cl.compute_workflow_nodes_info(response['data'])
```

The returned `nodes` data structure is a list of dictionaries. Each dictionary represents the data for a workflow node containing a `piping_id`, `compute_resource_name`, `title` and a list of dictionaries called `plugin_parameter_defaults`. Each dictionary in this list in turn has `name` and `default` keys. By default the `plugin_parameter_defaults` list is only included when the node has some parameters without a default value in the corresponding pipeline. 

The `nodes` list can then be modified to specify a different compute environment, plugin instance title and default parameters for each node in the workflow:

```python
[{'piping_id': 6, 'previous_piping_id': None, 'compute_resource_name': 'host', 'title': ''}, {'piping_id': 7, 'previous_piping_id': 6, 'compute_resource_name': 'host', 'title': ''}, {'piping_id': 8, 'previous_piping_id': 6, 'compute_resource_name': 'host', 'title': ''}, {'piping_id': 9, 'previous_piping_id': 8, 'compute_resource_name': 'host', 'title': ''}]
```

##### Finally create the workflow using the corresponding pipeline `id` and previous `nodes` list and `pl-dircopy` plugin instance's `id`:

```python
previous_inst_id = dircopy_inst['id']
dicom_anon_workflow = cl.create_workflow(pipeline_id, {'previous_plugin_inst_id': previous_inst_id, 'nodes_info': json.dumps(nodes)})
```

The returned dictionary contains the `id` of the created workflow and other metadata. Importantly it includes the `created_plugin_inst_ids` string which is a comma-separated list of created plugin instance ids. The first id in the list corresponds to the root of the created plugin instance tree:

```python
{'id': 1, 'creation_date': '2022-04-24T18:51:00.967721-04:00', 'created_plugin_inst_ids': '2,3,4,5', 'pipeline_id': 3, 'pipeline_name': 'DICOM anonymization', 'owner_username': 'cube'}
```


#### Attach `FreeSurfer with Report and Overlays` workflow to `pl-pfdicom_tagsub` plugin instance from previous workflow:

##### First search for the plugin instance corresponding to the `pl-pfdicom_tagsub` plugin in the previously created tree of plugin instances with a root plugin instance `id` given by `created_plg_inst_id_list[0]`:

```python
created_plg_inst_id_list = dicom_anon_workflow['created_plugin_inst_ids'].split(',')
hits = cl.get_plugin_instances({'root_id': created_plg_inst_id_list[0], 'plugin_name': 'pl-pfdicom_tagsub'})
```

The returned dictionary contains a `data` key whose value is a list of dictionaries which in turn contain the `id` and other metadata for each plugin instance that matched the search criteria:

```python
{'data': [{'id': 4, 'title': '', 'previous_id': 2, 'compute_resource_name': 'host', 'plugin_id': 22, 'plugin_name': 'pl-pfdicom_tagsub', 'plugin_version': '3.2.4', 'plugin_type': 'ds', 'feed_id': 1, 'start_date': '2022-04-24T18:51:00.897875-04:00', 'end_date': '2022-04-24T18:52:22.774168-04:00', 'output_path': 'cube/feed_1/pl-dircopy_1/pl-simpledsapp_2/pl-pfdicom_tagsub_4/data', 'status': 'finishedSuccessfully', 'summary': '{"pushPath": {"status": true}, "pullPath": {"status": true}, "compute": {"submit": {"status": true}, "return": {"status": true, "job_status": "finishedSuccessfully", "job_logs": "\\r\\n\\r\\n        __    _ _                      _                        _     \\r\\n       / _|  | (_)                    | |                      | |    \\r\\n _ __ | |_ __| |_  ___ ___  _ __ ___  | |_ __ _  __ _ ___ _   _| |__  \\r\\n| \'_ \\\\|  _/ _` | |/ __/ _ \\\\| \'_ ` _ \\\\ | __/ _` |/ _` / __| | | | \'_ \\\\ \\r\\n| |_) | || (_| | | (_| (_) | | | | | || || (_| | (_| \\\\__ \\\\ |_| | |_) |\\r\\n| .__/|_| \\\\__,_|_|\\\\___\\\\___/|_| |_| |_| \\\\__\\\\__,_|\\\\__, |___/\\\\__,_|_.__/ \\r\\n| |                                ______        __/ |                \\r\\n|_|                               |______|      |___/                 \\r\\n\\r\\n\\r\\nVersion: 3.2.4\\r\\n"}}}', 'raw': 'eJyFU9Fu2yAU/RXkqVrXxibxnKzL26a85KWa1GkPk6VbYpOYzcaWwdOiuv++e8FOsjRVQXDhnHPPBZM8BVldNZ2VwZI9Bb9UjjHIilaZEDdhEkxYoCqxIz7Yap2bjDdl2GxzhYlgxc50GxJllUvlnWl5WWei5BulebO3Ra3ZGZpnLvOh27AwNOKPVBqPUEkrhn3d2SMg/1qpjUKbCBMRwNS13tbsm7BKansvKjm5Ao2hbzy0XsEJyW5vR+16hcoqn/ef4IAQ/SXLpKEa9121ke0guoMz/MTpq2ptsRKWShvbVuZ3f+PadAbnEkpr5TK6KfZGZUrowT+Bd3iXA2ussp3FYpP/4Dxv8Qwe46YQreRK48dX+rDH77WrcU8PYaywnXHPpbQyhcwfOneLbVeWe1JUuBlfdJAQbBUSVlQNEfE0jsNpEsbJ9zhezmfL+edolizuFov5TxKX9c7VSNtU02BDA3AzA3axvQKPxIkTZ9Az1rNr+HBJ32O/2AbCOQEdBwGKLmAENzzlVgPPHMs8SKdxGeCdevYeWJqiM+C5HikHI60diuSjWyIBg8LN3Bd23TkMbj1eCme6nScpXntw7Cc8zWkKvoLPIK33irBiPwgmgCtagJscPg5CBo0LdDvgYxa5jId77Y2ObwwAcNzxlynOCd5y6r1Tf9zxF5rxB0bjh2zpv7hkH6M4SggJnp//AXMOYXk=', 'owner_username': 'cube', 'cpu_limit': 2000, 'memory_limit': 2000, 'number_of_workers': 1, 'gpu_limit': 0, 'size': 44662118, 'error_code': ''}], 'hasNextPage': False, 'hasPreviousPage': False, 'total': 1}
```

##### Then compute the required `nodes` data structure as before:

```python
pipeline_id = fs_report_overlay_pipeline['id']
# attempt to fetch all parameters in a single request by setting a very high limit
response = cl.get_pipeline_default_parameters(pipeline_id, {'limit': 1000})
nodes = cl.compute_workflow_nodes_info(response['data'])
```

##### Finally create the workflow using the corresponding pipeline `id` and previous `nodes` list and `pl-pfdicom_tagsub` plugin instance's `id`:

```python
previous_inst_id = hits['data'][0]['id']
fs_report_overlay_workflow = cl.create_workflow(pipeline_id, {'previous_plugin_inst_id': previous_inst_id, 'nodes_info': json.dumps(nodes)})
```
