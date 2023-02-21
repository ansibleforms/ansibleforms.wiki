[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S6S87SJVW)

## Tuning the app
The ansibleforms application can be tuned using [**environment variables**](https://github.com/ansibleguy76/ansibleforms/wiki/0.-Environment-variables)   
  
## The forms
The forms itself are defined in **one or more yaml files**.  
A base `forms.yaml` file is mandatory (containing categories, roles and forms).  
To make it more granular, a subdirectory `/forms` can be added with more yaml files.  
All yaml's will be merged into one when loaded.  
  
* [**The forms.yaml**](https://github.com/ansibleguy76/ansibleforms/wiki/1.-Forms.yaml-file)  
* [**Form fields**](https://github.com/ansibleguy76/ansibleforms/wiki/1.1.-Formfields)  
* [**ALL field properties**](https://github.com/ansibleguy76/ansibleforms/wiki/1.2.-ALL-Field-properties) 
  
## More info
* [**See screenshots**](https://github.com/ansibleguy76/ansibleforms/wiki/2.-Screenshot)  
* [**Frequently Asked Questions**](https://github.com/ansibleguy76/ansibleforms/wiki/3.-FAQ)  
  
## Security
[**For all security concerns and questions**](https://github.com/ansibleguy76/ansibleforms/wiki/Security-Concerns)

## Directory structure
```
/persistent_volume/       # your persistent volume (mapped, mounted, claimed, ...)
    certificates/         # holds the https certificate files
    forms_backups/        # holds the forms backups
    forms.yaml            # the master forms yaml file (holding categories, roles, constants and forms
    forms/                # a subfolder that holds forms grouped together in individual yaml files
        vmware.yaml       # an example, holding vmware-related forms
        maintenance.yaml  # an example, holding maintenance-related forms
    globals.yaml          # optional other yaml file you want to use to load information into your forms
    logs/                 # the log-file directory
    playbooks/            # if not using AWX/Tower, this is where your playbooks will be
    repositories/         # in case you use git repos, you can add them here
```
