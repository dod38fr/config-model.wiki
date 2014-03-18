## Installation
### Debian/Ubuntu

On Debian/Ubuntu:

    apt-get install libconfig-model-lcdproc-perl

To get the optional graphical interface, add:

    apt-get install libconfig-model-tkui-perl

### Others

Run

    cpanm Config::Model::LcdProc
    cpanm Config::Model::TkUI

## Checking your configuration

### Usual case

Since `/etc/LCDd.conf` is owned by root, using `sudo` is necessary. 

Most of the time, running `sudo cme check lcdproc` is enough to check your configuration. If all is well, `cme` will show:
```
$ sudo cme check lcdproc
loading data
checking data
check done
```
### Checking configuration the first time

`LCDd.conf` delivered with `lcdproc` provides a configuration for *all* available drivers. `cme` will consider valid only the configuration enabled in `server` section. So `cme` will complain about the file provided by `lcdproc`:

```
$ sudo cme check lcdproc
loading data
Configuration item 'LCDd' (class LCDd) has a Load data structure (perl) error:
        load_data: tried to load hidden element 'CFontz' with
$wrong data = {
                'OffBrightness' => '0',
                'Brightness' => '1000',
                'Size' => '20x4',
                'NewFirmware' => 'no',
                'Reboot' => 'no',
                'Device' => '/dev/ttyS0',
                'Contrast' => '350',
                'Speed' => '9600'
              };
```

The solution is to use `-force` option so the configuration for unused driver is ignored:
```
$ sudo cme check lcdproc -force
loading data
checking data
check done
```

### How to fix the configuration issues

To avoid using `-force`, you can choose to edit `LCDd.conf` and remove the unused configuration. Or you can run `sudo cme fix lcdproc -force`.

Then, a check will succeed without `-force` option:
```
$ sudo cme check lcdproc 
loading data
checking data
check done
```


## Graphical interface

Once you run `sudo cme edit lcdproc -force` (`-force` option may not be needed), you will see a window like:

![TkUI main screenshot](images/lcdproc-main.png)

The green arrow means that the value is different from the default value. For instance Driver  
is set to `curses`. This screen shot was taken after loading the configuration file provided by lcdproc 0.5.4 where Driver is indeed set to `curses`.

This driver is probably not what you need. The first thing to do is:
* right-click on Driver
* set the driver you need (e.g `imon`)
* click on store
* note that the `curses` line at the bottom of the left window was replaced by `imon`

![open server](images/lcdproc-imon.png)

Continuing with `imon` example, you can now close the `server` entry
(to make room) by clicking on `-` left of `server` and open the `imon`
configuration by clicking on the '+` left of imon:

![open imon](images/lcdproc-imon-edit.png)

You'll probably need to change imon device file:

* right click on `Device`
* change the device file value
* store the value

Once, this is done, you need to save the changes to the configuration by
clicking on File->save menu.

## Term interface

## common tasks with the command line


