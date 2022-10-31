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
{'id': 3, 'name': 'DICOM anonymization simple', 'locked': True, 'authors': 'Rudolph Pienaar<rudolph.pienaar@childrens.harvard.edu', 'category': 'Medical Imaging', 'description': 'Anonymize an input directory of DICOM files and nothing else', 'owner_username': 'cube', 'creation_date': '2022-10-31T16:21:47.304559-04:00', 'modification_date': '2022-10-31T16:21:47.304573-04:00'}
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
{'data': [{'id': 3, 'creation_date': '2022-10-31T15:32:06.484776-04:00', 'name': 'pl-dircopy', 'version': '2.1.1', 'dock_image': 'fnndsc/pl-dircopy:2.1.1', 'public_repo': 'https://github.com/FNNDSC/pl-dircopy', 'icon': '', 'type': 'fs', 'stars': 0, 'authors': 'FNNDSC <dev@babyMRI.org>', 'title': 'A ChRIS fs app to copy obj storage directories', 'category': 'utility', 'description': 'A plugin fs app to copy one or more obj storage directories', 'documentation': 'http://wiki', 'license': 'MIT', 'execshell': '/usr/local/bin/python', 'selfpath': '/usr/local/bin', 'selfexec': 'dircopy', 'min_number_of_workers': 1, 'max_number_of_workers': 1, 'min_cpu_limit': 1000, 'max_cpu_limit': 2147483647, 'min_memory_limit': 200, 'max_memory_limit': 2147483647, 'min_gpu_limit': 0, 'max_gpu_limit': 0}], 'hasNextPage': False, 'hasPreviousPage': False, 'total': 1}
```


#### Create a feed with previously uploaded DICOM files and using `pl-dircopy` plugin:

```python
dircopy_id = hits['data'][0]['id'] 
dircopy_inst = cl.create_plugin_instance(dircopy_id, {'dir': 'cube/uploads/SAG-anon/'})
```

The returned dictionary contains the `id` of the created plugin instance and other metadata:

```python
{'id': 1, 'title': '', 'compute_resource_name': 'host', 'plugin_id': 3, 'plugin_name': 'pl-dircopy', 'plugin_version': '2.1.1', 'plugin_type': 'fs', 'feed_id': 1, 'start_date': '2022-10-31T18:30:07.791731-04:00', 'end_date': '2022-10-31T18:30:07.791739-04:00', 'output_path': 'cube/feed_1/pl-dircopy_1/data', 'status': 'scheduled', 'summary': '', 'raw': '', 'owner_username': 'cube', 'cpu_limit': 1000, 'memory_limit': 200, 'number_of_workers': 1, 'gpu_limit': 0, 'size': 0, 'error_code': ''}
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
[{'piping_id': 6, 'previous_piping_id': None, 'compute_resource_name': 'host', 'title': 'pl-simpledsapp1'}, {'piping_id': 7, 'previous_piping_id': 6, 'compute_resource_name': 'host', 'title': 'pl-pfdicom_tagsub1'}]
```

##### Finally create the workflow using the corresponding pipeline `id` and previous `nodes` list and `pl-dircopy` plugin instance's `id`:

```python
previous_inst_id = dircopy_inst['id']
dicom_anon_workflow = cl.create_workflow(pipeline_id, {'previous_plugin_inst_id': previous_inst_id, 'nodes_info': json.dumps(nodes)})
```

The returned dictionary contains the `id` of the created workflow and other metadata. 

```python
{'id': 1, 'creation_date': '2022-10-31T18:34:27.700340-04:00', 'title': 'DICOM anonymization simple', 'pipeline_id': 3, 'pipeline_name': 'DICOM anonymization simple', 'owner_username': 'cube'}
```

The list of plugin instances created by the workflow can be returned:

```python
workflow_id = dicom_anon_workflow['id']
# attempt to fetch all the created plugin instances in a single request by setting a very high limit
hits = cl.get_workflow_plugin_instances(workflow_id, {'limit': 1000})
```

The returned dictionary contains a `data` key whose value is a list of dictionaries which in turn contain the `id`, `title` and other metadata for each created plugin instance.

#### Attach `FreeSurfer with Report and Overlays` workflow to `pl-pfdicom_tagsub` plugin instance from previous workflow:

##### First search for the plugin instance corresponding to the `pl-pfdicom_tagsub1` title in the previously created tree of plugin instances:

```python
hits = cl.get_plugin_instances({'workflow_id': workflow_id, 'title': 'pl-pfdicom_tagsub1'})
```

The returned dictionary contains a `data` key whose value is a list of dictionaries which in turn contain the `id` and other metadata for the searched plugin instance:

```python
{'data': [{'id': 3, 'title': 'pl-pfdicom_tagsub1', 'previous_id': 2, 'compute_resource_name': 'host', 'plugin_id': 8, 'plugin_name': 'pl-pfdicom_tagsub', 'plugin_version': '3.2.4', 'plugin_type': 'ds', 'feed_id': 1, 'start_date': '2022-10-31T18:34:27.743972-04:00', 'end_date': '2022-10-31T18:35:44.247889-04:00', 'output_path': 'cube/feed_1/pl-dircopy_1/pl-simpledsapp_2/pl-pfdicom_tagsub_3/data', 'status': 'finishedSuccessfully', 'pipeline_id': 3, 'pipeline_name': 'DICOM anonymization simple', 'workflow_id': 1, 'summary': '{"pushPath": {"status": true}, "pullPath": {"status": true}, "compute": {"submit": {"status": true}, "return": {"status": true, "job_status": "finishedSuccessfully", "job_logs": "\\r\\n\\r\\n        __    _ _                      _                        _     \\r\\n       / _|  | (_)                    | |                      | |    \\r\\n _ __ | |_ __| |_  ___ ___  _ __ ___  | |_ __ _  __ _ ___ _   _| |__  \\r\\n| \'_ \\\\|  _/ _` | |/ __/ _ \\\\| \'_ ` _ \\\\ | __/ _` |/ _` / __| | | | \'_ \\\\ \\r\\n| |_) | || (_| | | (_| (_) | | | | | || || (_| | (_| \\\\__ \\\\ |_| | |_) |\\r\\n| .__/|_| \\\\__,_|_|\\\\___\\\\___/|_| |_| |_| \\\\__\\\\__,_|\\\\__, |___/\\\\__,_|_.__/ \\r\\n| |                                ______        __/ |                \\r\\n|_|                               |______|      |___/                 \\r\\n\\r\\n\\r\\nVersion: 3.2.4\\r\\n"}}}', 'raw': 'eJyFVMFu2zAM/RXBw5Cuja3UbpfCtw299FIU6LDDYIBVbCXWZsuBJQ8L6v77SNpusjTFJEgU3yMfpTDJc5A39bbzOkjFc/DTFGiDvGyNC9EJk2AuAlOrDfHB2trC5XJbhdt1YTARvNq4bpUmURxdUWhes4DsXCurJleVXBkrtztfNlYcoUXO+Y/dSoShU7+1sXiRWns1+k3n94D+47V1BmUiTEQAU+/suhGzB+WNtv5e1Xr+ESyafjtAd7dwQIqLC/EwERhZF9f9El4Ror/kuXZU5L6rV7odg27gCD9Q+mpaX94qT6Wdb2v3qz/nsbiE4xBKa3UanZc7Z3Kj7Kh/BR/wMa+s88Z3HovN/4GLosU7MDYT0pWq1dJYbIKxm8nHT2zToE+tcF75znHbjDWu1MVjx89Yd1W1o4ganamzYwjB3iDhVb0lIl7EcXi5CJPLb3GcJtdpHEfJ5+UiXiQ3yx8UXjUbrpK1maUlxgHAuwBxcrwDT8SBkhTQC9GLM/h0Kr7HeXKMBCsBXQcBsmzQAq+B4tPIC2bFANJtOAMGpV7MQGQZKgPe64ly0NKZUSSf+IgEjBG8y6EwT1YY1Xp8FO70uoEkezaA0zzgac8yGCoMGRQ7aEVYsR8D5oAnOgBvjE+LkDGGDb0O5JRFKtPl3uvRvscAAHtPvk1hJfifUj8o9XtPvomZvmC0vuuWfo6p4H8eQoKXl7+Kl2NI', 'owner_username': 'cube', 'cpu_limit': 2000, 'memory_limit': 2000, 'number_of_workers': 1, 'gpu_limit': 0, 'size': 44660584, 'error_code': ''}], 'hasNextPage': False, 'hasPreviousPage': False, 'total': 1}
```

##### Then compute the required `nodes` data structure as before:

```python
pipeline_id = fs_report_overlay_pipeline['id']
# attempt to fetch all parameters in a single request by setting a very high limit
response = cl.get_pipeline_default_parameters(pipeline_id, {'limit': 1000})
nodes = cl.compute_workflow_nodes_info(response['data'])
```

##### Finally create the workflow using the corresponding pipeline `id` and previous `nodes` list and `pl-pfdicom_tagsub1` plugin instance's `id`:

```python
previous_inst_id = hits['data'][0]['id']
fs_report_overlay_workflow = cl.create_workflow(pipeline_id, {'previous_plugin_inst_id': previous_inst_id, 'nodes_info': json.dumps(nodes)})
```
