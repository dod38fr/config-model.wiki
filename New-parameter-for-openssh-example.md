# Maintenance example: how to add a new parameter to OpenSsh model

## What's wrong with OpenSsh model ?

A ssh_config file containing the ControlPersist parameter will trigger an error. This parameter is missing for the OpenSsh model.

Let's see how can this be fixed.

## get the source Luke

First get the source code for the model. The easiest way is to clone the git repository:

	git clone git://github.com/dod38fr/config-model-openssh.git

## install required tools

Then to update the OpenSsh model, you must install a GUI that will help you in this task. This GUI is provided by [Config::Model::Itself](http://search.cpan.org/dist/Config-Model-Itself/). On Debian/Ubuntu, you can install it with

	sudo aptitude install libconfig-model-itself-perl

Otherwise, use [cpanm](http://search.cpan.org/dist/App-cpanminus/).

## Launch the GUI

In the directory `config-model-openssh` installed by git, run

	config-model-edit -model Ssh

You should get this window:

![config-model-edit start](images/ssh-start.png)

Click on the [+] box besides `class` to get the list of configuratin class provided with OpenSsh model:

![config-model-edit start](images/ssh-classes.png)

This still does not tell us where to put the new parameters. Since the new parameter is listed in the man pages right after `ControlPath`, the best is to place the new `ControlPersist` parameter right after `ControlPath`.

Let's search for `ControlPath` in the GUI. Use menu Edit&rarr;Find and type "ControlPath" in the bottom field:

![config-model-edit start](images/ssh-find.png)

Click on "next" and you will land in the description field of the "ControlMaster" parameter. Why ? Because its description mentions ControlPath. 

Now, use the scroller on the left to go to the "element" parent node and right click on it. You will get on the right of the window a widget to edit the content of "element" so you can add "ControlPersist":

![config-model-edit start](images/ssh-element-edit.png)

In this widget, select "ControlPath", type "ControlPersist" in the edit field:

![config-model-edit start](images/ssh-element-add.png)

and click on the big green arrow. This will insert the new "ControlPersist" element right after "ControlPath". On the widget on left side, open "ControlPersist" and right click on it:

![config-model-edit start](images/ssh-cp-edit.png)





