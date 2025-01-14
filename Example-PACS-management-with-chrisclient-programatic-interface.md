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