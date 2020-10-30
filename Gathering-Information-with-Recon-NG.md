## Introduction
Recon-NG is a fantastic tool for gathering the information you'll need to test the security of your organisation. 

## Workspaces
When you run Recon-NG you will be in the 'default' workspace. It's always good practice to seperate out the work you are doing, so we'll run Recon-NG and create a new workspace.

````
./recon-ng/recon-ng
workspaces create newproject
````

When you launch Recon-NG in the future, you load your workspace like this:

````
./recon-ng/recon-ng`
workspaces load newproject
````

Or with even less typing:

`./recon-ng/recon-ng -w newproject`


***


