# Maintenance example: how to add a new parameter to OpenSsh model

## What's wrong with OpenSsh model ?

A ssh_config file containing the ControlPersist parameter will trigger an error. This parameter is missing for the OpenSsh model.

Let's see how can this be fixed.

## get the source Luke

First get the source code for the model. The easiest way is to clone the git repository:

 git clone git://github.com/dod38fr/config-model-openssh.git


